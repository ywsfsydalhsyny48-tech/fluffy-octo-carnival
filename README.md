<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="theme-color" content="#0f172a" />
  <title>تاجر برو | كاشير وإدارة محلات</title>
  <style>
    :root{--bg:#0b1220;--card:#121c31;--line:#243352;--txt:#f1f5f9;--mut:#94a3b8;--pri:#10b981;--warn:#f59e0b;--err:#ef4444}
    *{box-sizing:border-box;font-family:system-ui,-apple-system,Segoe UI,Tahoma,sans-serif}
    body{margin:0;background:var(--bg);color:var(--txt)}
    header{display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:space-between;padding:12px 16px;background:#0f172a;border-bottom:1px solid var(--line);position:sticky;top:0;z-index:10}
    nav{display:flex;gap:6px;flex-wrap:wrap}
    button,input,select{background:#0b1220;color:var(--txt);border:1px solid var(--line);border-radius:8px;padding:8px 10px;font-size:14px}
    button{cursor:pointer}
    button.pri{background:var(--pri);color:#042117;border:none;font-weight:700}
    button.active{outline:2px solid var(--pri)}
    main{max-width:1100px;margin:16px auto;padding:0 12px;display:grid;gap:14px}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:10px}
    .card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px}
    table{width:100%;border-collapse:collapse;margin-top:8px;font-size:14px}
    th,td{border-bottom:1px solid var(--line);padding:8px;text-align:right}
    .row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
    .muted{color:var(--mut);font-size:13px}
    .hide{display:none}
  </style>
</head>
<body>
<header>
  <div>
    <strong>تاجر برو POS</strong>
    <span class="muted" id="deviceBadge">أوفلاين</span>
  </div>
  <nav id="tabs">
    <button class="active" data-tab="pos">الكاشير</button>
    <button data-tab="inv">المخزون</button>
    <button data-tab="parties">العملاء والموردين</button>
    <button data-tab="devices">4 هواتف ومزامنة</button>
  </nav>
</header>

<main>
  <section id="tab-pos" class="card">
    <div class="row" style="justify-content:space-between">
      <h3 style="margin:0">نقطة البيع</h3>
      <select id="posCustomer"><option value="">بيع نقدي عام</option></select>
    </div>
    <div class="row" style="margin-top:10px">
      <select id="posItem"></select>
      <input id="posQty" type="number" min="1" value="1" style="width:90px" />
      <button class="pri" id="addCart">إضافة للفاتورة</button>
    </div>
    <table>
      <thead><tr><th>الصنف</th><th>الكمية</th><th>السعر</th><th>الإجمالي</th><th></th></tr></thead>
      <tbody id="cartBody"></tbody>
    </table>
    <div class="row" style="justify-content:space-between;margin-top:12px">
      <strong>الإجمالي: <span id="cartTotal">0</span></strong>
      <div class="row">
        <button id="clearCart">تفريغ</button>
        <button class="pri" id="checkout">إتمام الفاتورة</button>
      </div>
    </div>
  </section>

  <section id="tab-inv" class="card hide">
    <h3 style="margin:0 0 10px">المخزون والأصناف</h3>
    <div class="row">
      <input id="pName" placeholder="اسم الصنف" />
      <input id="pPrice" type="number" placeholder="سعر البيع" style="width:120px" />
      <input id="pQty" type="number" placeholder="الكمية" style="width:110px" />
      <button class="pri" id="saveItem">حفظ الصنف</button>
    </div>
    <table>
      <thead><tr><th>الصنف</th><th>السعر</th><th>الكمية</th></tr></thead>
      <tbody id="invBody"></tbody>
    </table>
  </section>

  <section id="tab-parties" class="card hide">
    <h3 style="margin:0 0 10px">العملاء والموردين</h3>
    <div class="row">
      <select id="partyType"><option value="customer">عميل</option><option value="supplier">مورد</option></select>
      <input id="partyName" placeholder="الاسم" />
      <input id="partyBal" type="number" placeholder="رصيد افتتاحي (+ عليه / - له)" style="width:220px" />
      <button class="pri" id="saveParty">إضافة</button>
    </div>
    <table>
      <thead><tr><th>النوع</th><th>الاسم</th><th>الرصيد</th></tr></thead>
      <tbody id="partiesBody"></tbody>
    </table>
  </section>

  <section id="tab-devices" class="card hide">
    <h3 style="margin:0 0 10px">إدارة 4 هواتف ومزامنة الأوفلاين</h3>
    <div class="grid" id="phonesGrid"></div>
    <div class="row" style="margin-top:12px">
      <button class="pri" id="exportBtn">تصدير نسخة JSON</button>
      <label class="muted" style="cursor:pointer">
        استيراد JSON
        <input type="file" id="importFile" accept=".json" style="display:none" />
      </label>
    </div>
    <textarea id="syncBox" rows="4" style="width:100%;margin-top:10px;background:#0b1220;color:#e2e8f0;border:1px solid var(--line);border-radius:8px;padding:8px" placeholder="كود مزامنة سريع للنسخ والمشاركة عبر واتساب..."></textarea>
    <div class="row" style="margin-top:8px">
      <button id="genCode">توليد كود مزامنة</button>
      <button class="pri" id="applyCode">تطبيق كود المزامنة</button>
    </div>
  </section>
</main>

<script>
const KEY = 'tajer_pos_v1';
const defaultData = () => ({
  items: [
    { id: 1, name: 'سكر 1 كجم', price: 35, qty: 40 },
    { id: 2, name: 'أرز 1 كجم', price: 32, qty: 50 }
  ],
  parties: [
    { id: 1, type: 'customer', name: 'محمود حسن', balance: 0 },
    { id: 2, type: 'supplier', name: 'شركة النور للجملة', balance: 0 }
  ],
  phones: ['هاتف 1 (رئيسي)', 'هاتف 2', 'هاتف 3', 'هاتف 4'],
  activePhone: 0
});
let db = JSON.parse(localStorage.getItem(KEY) || 'null') || defaultData();
let cart = [];
const bc = ('BroadcastChannel' in window) ? new BroadcastChannel('tajer_pos_sync') : null;

function save(broadcast = true){
  localStorage.setItem(KEY, JSON.stringify(db));
  if (broadcast && bc) bc.postMessage(db);
  render();
}
if (bc) bc.onmessage = e => { if (e.data) { db = e.data; localStorage.setItem(KEY, JSON.stringify(db)); render(); } };

document.querySelectorAll('#tabs button').forEach(btn => {
  btn.onclick = () => {
    document.querySelectorAll('#tabs button').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    document.querySelectorAll('main section').forEach(s => s.classList.add('hide'));
    document.getElementById('tab-' + btn.dataset.tab).classList.remove('hide');
  };
});

function render(){
  document.getElementById('deviceBadge').textContent = 'أوفلاين • ' + (db.phones[db.activePhone] || 'هاتف 1');
  const posItem = document.getElementById('posItem');
  posItem.innerHTML = db.items.map(i => `<option value="${i.id}">${i.name} (${i.price} - متاح ${i.qty})</option>`).join('');
  const posCust = document.getElementById('posCustomer');
  const curCust = posCust.value;
  posCust.innerHTML = '<option value="">بيع نقدي عام</option>' + db.parties.filter(p=>p.type==='customer').map(p=>`<option value="${p.id}">${p.name}</option>`).join('');
  posCust.value = curCust;

  document.getElementById('invBody').innerHTML = db.items.map(i=>`<tr><td>${i.name}</td><td>${i.price}</td><td>${i.qty}</td></tr>`).join('');
  document.getElementById('partiesBody').innerHTML = db.parties.map(p=>`<tr><td>${p.type==='customer'?'عميل':'مورد'}</td><td>${p.name}</td><td>${p.balance}</td></tr>`).join('');

  let total = 0;
  document.getElementById('cartBody').innerHTML = cart.map((c,idx)=>{
    const sum = c.qty * c.price; total += sum;
    return `<tr><td>${c.name}</td><td>${c.qty}</td><td>${c.price}</td><td>${sum}</td><td><button onclick="removeCart(${idx})">حذف</button></td></tr>`;
  }).join('');
  document.getElementById('cartTotal').textContent = total;

  document.getElementById('phonesGrid').innerHTML = db.phones.map((name,i)=>`
    <div class="card">
      <div class="muted">خانة ${i+1} من 4</div>
      <input value="${name}" onchange="db.phones[${i}]=this.value;save()" style="width:100%;margin-top:6px" />
      <button class="${db.activePhone===i?'pri':''}" style="margin-top:8px;width:100%" onclick="db.activePhone=${i};save()">${db.activePhone===i?'الجهاز النشط':'تفعيل هذا الهاتف'}</button>
    </div>
  `).join('');
}
window.removeCart = idx => { cart.splice(idx,1); render(); };

document.getElementById('addCart').onclick = () => {
  const id = +document.getElementById('posItem').value;
  const qty = Math.max(1, +document.getElementById('posQty').value || 1);
  const item = db.items.find(x=>x.id===id);
  if (!item || item.qty < qty) return alert('الكمية غير متوفرة');
  const existing = cart.find(x=>x.id===id);
  if (existing) existing.qty += qty; else cart.push({ id:item.id, name:item.name, price:item.price, qty });
  render();
};
document.getElementById('clearCart').onclick = () => { cart = []; render(); };
document.getElementById('checkout').onclick = () => {
  if (!cart.length) return;
  let total = 0;
  cart.forEach(c => {
    const item = db.items.find(x=>x.id===c.id);
    if (item) item.qty = Math.max(0, item.qty - c.qty);
    total += c.qty * c.price;
  });
  const custId = +document.getElementById('posCustomer').value;
  if (custId) {
    const cust = db.parties.find(p=>p.id===custId);
    if (cust) cust.balance += total;
  }
  cart = [];
  save();
  alert('تم حفظ الفاتورة وتحديث المخزون: ' + total);
};
document.getElementById('saveItem').onclick = () => {
  const name = document.getElementById('pName').value.trim();
  const price = +document.getElementById('pPrice').value || 0;
  const qty = +document.getElementById('pQty').value || 0;
  if (!name) return;
  db.items.push({ id: Date.now(), name, price, qty });
  document.getElementById('pName').value = '';
  save();
};
document.getElementById('saveParty').onclick = () => {
  const type = document.getElementById('partyType').value;
  const name = document.getElementById('partyName').value.trim();
  const balance = +document.getElementById('partyBal').value || 0;
  if (!name) return;
  db.parties.push({ id: Date.now(), type, name, balance });
  document.getElementById('partyName').value = '';
  save();
};
document.getElementById('exportBtn').onclick = () => {
  const blob = new Blob([JSON.stringify(db, null, 2)], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'pos-backup.json';
  a.click();
};
document.getElementById('importFile').onchange = e => {
  const f = e.target.files[0]; if (!f) return;
  const r = new FileReader();
  r.onload = () => { try { db = JSON.parse(r.result); save(); alert('تم الاستيراد'); } catch { alert('ملف غير صالح'); } };
  r.readAsText(f);
};
document.getElementById('genCode').onclick = () => {
  document.getElementById('syncBox').value = btoa(unescape(encodeURIComponent(JSON.stringify(db))));
};
document.getElementById('applyCode').onclick = () => {
  try {
    const raw = decodeURIComponent(escape(atob(document.getElementById('syncBox').value.trim())));
    db = JSON.parse(raw);
    save();
    alert('تمت مزامنة البيانات بنجاح');
  } catch { alert('كود المزامنة غير صحيح'); }
};
render();
</script>
</body>
</html>
