<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Corvex Band Explorer</title>
<style>
  :root { color-scheme: dark; }
  * { box-sizing: border-box; }
  body { margin: 0; font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; background: #0b0d10; color: #e8eaed; }
  header { padding: 16px; border-bottom: 1px solid #22262c; }
  h1 { font-size: 18px; margin: 0 0 4px; }
  .sub { color: #8a919c; font-size: 13px; line-height: 1.4; }
  main { padding: 16px; display: grid; gap: 14px; max-width: 720px; margin: 0 auto; }
  .card { background: #14171c; border: 1px solid #22262c; border-radius: 14px; padding: 14px; }
  .row { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; }
  .row + .row { margin-top: 10px; }
  button { background: #2a6df4; color: #fff; border: 0; border-radius: 10px; padding: 10px 14px; font-size: 14px; cursor: pointer; }
  button:disabled { background: #2a3140; color: #6b7280; cursor: not-allowed; }
  button.ghost { background: #1d2229; color: #cfd3da; border: 1px solid #2c323c; }
  input, select { background: #0e1014; color: #e8eaed; border: 1px solid #2c323c; border-radius: 10px; padding: 9px 10px; font-size: 14px; }
  input.wide, select.wide { flex: 1; min-width: 180px; }
  .stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
  .stat { background: #0e1014; border-radius: 12px; padding: 12px; text-align: center; }
  .stat b { display: block; font-size: 28px; font-variant-numeric: tabular-nums; }
  .stat span { color: #8a919c; font-size: 12px; }
  pre { background: #0e1014; border: 1px solid #22262c; border-radius: 10px; padding: 10px; height: 300px; overflow: auto; font-size: 12px; line-height: 1.4; margin: 0; white-space: pre-wrap; word-break: break-all; }
  .status { font-size: 13px; color: #8a919c; }
  .ok { color: #34d399; }
  .bad { color: #f87171; }
</style>
</head>
<body>
<header>
  <h1>Corvex Band Explorer</h1>
  <div class="sub">Connects to the band over Bluetooth, lists what it exposes, and lets you send test bytes. Use Chrome on Android or desktop. Close the AILKIN app first, since most bands link to one phone at a time.</div>
</header>

<main>
  <section class="card">
    <div class="row">
      <button id="connect">Connect to band</button>
      <button id="disconnect" class="ghost" disabled>Disconnect</button>
      <span id="state" class="status">Not connected</span>
    </div>
    <div class="row">
      <input id="extra" class="wide" placeholder="Extra service UUIDs, comma-separated (optional)">
    </div>
  </section>

  <section class="card">
    <div class="stats">
      <div class="stat"><b id="hr">--</b><span>Heart rate (bpm)</span></div>
      <div class="stat"><b id="batt">--</b><span>Battery (%)</span></div>
      <div class="stat"><b id="svc">0</b><span>Services found</span></div>
    </div>
  </section>

  <section class="card">
    <div class="row">
      <select id="writeChar" class="wide"></select>
      <select id="mode">
        <option value="resp">with response</option>
        <option value="noresp">no response</option>
      </select>
    </div>
    <div class="row">
      <input id="bytes" class="wide" placeholder="Hex bytes to send, e.g. 01 0a ff">
      <button id="send" disabled>Send</button>
    </div>
    <div class="row">
      <button id="copy" class="ghost">Copy log</button>
      <button id="clear" class="ghost">Clear log</button>
    </div>
  </section>

  <section class="card">
    <pre id="log"></pre>
  </section>
</main>

<script>
const $ = id => document.getElementById(id);
const logEl = $('log');

const HR_MEASUREMENT = '00002a37-0000-1000-8000-00805f9b34fb';
const BATTERY_LEVEL  = '00002a19-0000-1000-8000-00805f9b34fb';

// Chrome only lets a page touch services it asked for up front.
// Add more with the "Extra service UUIDs" box if the band uses a vendor service not listed here.
const OPTIONAL_SERVICES = [
  'heart_rate', 'battery_service', 'device_information', 'generic_access',
  0xfff0, 0xffe0, 0xffb0, 0xff00, 0xfee7, 0xfee0, 0xfeea, 0xfd00
];

let device = null;
let server = null;
let writable = [];

function log(msg) {
  const t = new Date().toLocaleTimeString();
  logEl.textContent += `[${t}] ${msg}\n`;
  if (logEl.textContent.length > 150000) logEl.textContent = logEl.textContent.slice(-100000);
  logEl.scrollTop = logEl.scrollHeight;
}

function toHex(dv) {
  return [...new Uint8Array(dv.buffer, dv.byteOffset, dv.byteLength)]
    .map(b => b.toString(16).padStart(2, '0')).join(' ');
}

// "fff0" or "0xfff0" becomes the 16-bit number Web Bluetooth expects; full UUIDs pass through.
function normalizeUuid(s) {
  const t = s.trim().toLowerCase().replace(/^0x/, '');
  if (!t) return null;
  return /^[0-9a-f]{4}$/.test(t) ? parseInt(t, 16) : t;
}

async function connect() {
  if (!navigator.bluetooth) {
    log('Web Bluetooth is not available here. Open this file in Chrome on Android or desktop.');
    return;
  }
  const extra = $('extra').value.split(',').map(normalizeUuid).filter(v => v !== null);
  const optional = [...new Set([...OPTIONAL_SERVICES, ...extra])];

  try {
    log('Opening the Bluetooth picker. Choose the band.');
    device = await navigator.bluetooth.requestDevice({ acceptAllDevices: true, optionalServices: optional });
  } catch (e) {
    log('No device chosen: ' + e.message);
    return;
  }

  device.addEventListener('gattserverdisconnected', onDisconnected);
  log(`Selected "${device.name || 'unnamed'}" (${device.id})`);
  await openGatt();
}

async function openGatt() {
  try {
    server = await device.gatt.connect();
  } catch (e) {
    log('Connect failed: ' + e.message + '. Make sure the AILKIN app is closed and the band is on and nearby.');
    return;
  }
  $('state').textContent = 'Connected';
  $('state').className = 'status ok';
  $('connect').disabled = true;
  $('disconnect').disabled = false;
  await explore();
}

async function explore() {
  writable = [];
  $('writeChar').innerHTML = '';
  $('send').disabled = true;

  const services = await server.getPrimaryServices();
  $('svc').textContent = services.length;
  log(`${services.length} service(s) visible to this page`);

  for (const svc of services) {
    log(`SERVICE ${svc.uuid}`);
    let chars;
    try {
      chars = await svc.getCharacteristics();
    } catch (e) {
      log('  could not list characteristics: ' + e.message);
      continue;
    }

    for (const c of chars) {
      const p = c.properties;
      const names = ['broadcast', 'read', 'writeWithoutResponse', 'write', 'notify', 'indicate'];
      const props = names.filter(k => p[k]).join(', ');
      log(`  CHAR ${c.uuid} [${props}]`);

      if (p.write || p.writeWithoutResponse) {
        writable.push(c);
        $('writeChar').add(new Option(c.uuid, String(writable.length - 1)));
      }

      if (p.read) {
        try {
          const v = await c.readValue();
          if (c.uuid === BATTERY_LEVEL) {
            $('batt').textContent = v.getUint8(0);
            log(`    battery: ${v.getUint8(0)}%`);
          } else {
            log(`    value: ${toHex(v)}`);
          }
        } catch (e) {
          log('    read failed: ' + e.message);
        }
      }

      if (p.notify || p.indicate) {
        c.addEventListener('characteristicvaluechanged', e => onValue(c.uuid, e.target.value));
        try {
          await c.startNotifications();
          log('    subscribed to notifications');
        } catch (e) {
          log('    subscribe failed: ' + e.message);
        }
      }
    }
  }

  if (writable.length) {
    $('send').disabled = false;
    log(`${writable.length} writable characteristic(s). Pick one, type hex bytes, press Send.`);
  } else {
    log('No writable characteristics found. Copy the log and send it over so the next version can target the right one.');
  }
}

function onValue(uuid, dv) {
  if (uuid === HR_MEASUREMENT) {
    const bpm = (dv.getUint8(0) & 0x01) ? dv.getUint16(1, true) : dv.getUint8(1);
    $('hr').textContent = bpm;
    return;
  }
  log(`NOTIFY ${uuid}: ${toHex(dv)}`);
}

async function send() {
  const c = writable[Number($('writeChar').value)];
  if (!c) return log('Pick a writable characteristic first.');

  const parts = $('bytes').value.trim().split(/[\s,]+/).filter(Boolean);
  if (!parts.length || !parts.every(p => /^(0x)?[0-9a-f]{1,2}$/i.test(p))) {
    return log('Enter bytes as hex, for example: 01 0a ff');
  }
  const data = new Uint8Array(parts.map(p => parseInt(p.replace(/^0x/i, ''), 16)));

  try {
    if ($('mode').value === 'resp') await c.writeValueWithResponse(data);
    else await c.writeValueWithoutResponse(data);
    log(`SENT ${toHex(data)} -> ${c.uuid}`);
  } catch (e) {
    log('Write failed: ' + e.message);
  }
}

function disconnect() {
  if (device && device.gatt.connected) device.gatt.disconnect();
}

function onDisconnected() {
  $('state').textContent = 'Disconnected';
  $('state').className = 'status bad';
  $('connect').disabled = false;
  $('disconnect').disabled = true;
  $('send').disabled = true;
  $('hr').textContent = '--';
  $('batt').textContent = '--';
  $('writeChar').innerHTML = '';
  writable = [];
  log('Disconnected');
}

async function copyLog() {
  try {
    await navigator.clipboard.writeText(logEl.textContent);
    log('Log copied to clipboard');
  } catch (e) {
    log('Copy was blocked. Select the log text and copy it manually.');
  }
}

$('connect').onclick = connect;
$('disconnect').onclick = disconnect;
$('send').onclick = send;
$('copy').onclick = copyLog;
$('clear').onclick = () => { logEl.textContent = ''; };

log('Tap "Connect to band" to start.');
if (!navigator.bluetooth) log('Web Bluetooth is not available in this browser.');
</script>
</body>
</html>

