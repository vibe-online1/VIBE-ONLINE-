<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>VIBE ONLINE</title>
<style>
:root{
 --bg:#100e15;--card:#1d1925;--text:#fff;
 --muted:#aaa0b5;--line:#382c42;
 --pink:#ed69ad;--purple:#9857ed;
}
body.light{
 --bg:#f7f3fa;--card:#fff;--text:#21172a;
 --muted:#756b7d;--line:#e6ddeb;
}
*{box-sizing:border-box}
body{
 margin:0;background:var(--bg);color:var(--text);
 font-family:Arial,sans-serif;padding-bottom:90px;
 transition:.2s
}
header{
 padding:15px;background:var(--card);
 border-bottom:1px solid var(--line);
 position:sticky;top:0;z-index:5
}
.top{
 max-width:1000px;margin:auto;
 display:flex;align-items:center;
 justify-content:space-between
}
.logo{font-size:23px;font-weight:900;letter-spacing:2px}
.logo span{
 background:linear-gradient(90deg,#ed69ad,#9857ed);
 color:transparent;background-clip:text
}
button,select,input{font:inherit}
button{cursor:pointer}
.theme,.secondary{
 background:var(--card);color:var(--text);
 border:1px solid var(--line);padding:11px;
 border-radius:12px
}
main{max-width:1000px;margin:auto;padding:16px}
.hero{
 padding:30px 22px;border-radius:23px;
 background:linear-gradient(125deg,#321c43,#17121f);
 border:1px solid #704080;margin:10px 0 25px
}
.hero small{letter-spacing:3px;color:#e9a1d1}
.hero h1{font-size:43px;margin:17px 0 8px}
.hero h1 span{
 background:linear-gradient(90deg,#ed69ad,#9857ed);
 color:transparent;background-clip:text
}
.hero p{color:#d9c9df;line-height:1.5}
.primary{
 background:linear-gradient(100deg,#ed69ad,#9857ed);
 color:white;border:0;border-radius:12px;
 padding:12px 17px;font-weight:bold
}
h2{font-size:22px}
.tools{display:flex;gap:8px;margin:15px 0}
.tools input,.tools select{
 min-width:0;width:100%;padding:12px;
 border-radius:12px;border:1px solid var(--line);
 background:var(--card);color:var(--text)
}
.grid{
 display:grid;grid-template-columns:repeat(2,minmax(0,1fr));
 gap:12px
}
.product{
 background:var(--card);border:1px solid var(--line);
 border-radius:17px;overflow:hidden
}
.visual{
 height:115px;display:grid;place-items:center;
 font-size:48px;
 background:linear-gradient(135deg,#ed69ad22,#9857ed40)
}
.info{padding:12px}
.info h3{font-size:15px;min-height:34px;margin:0 0 8px}
.info p{font-size:12px;color:var(--muted);min-height:29px}
.price{font-size:20px;font-weight:bold;margin:10px 0}
.info button{width:100%}
.field{
 width:100%;padding:11px;border-radius:10px;
 background:var(--bg);color:var(--text);
 border:1px solid var(--line);margin:7px 0
}
.page{display:none}
.page.active{display:block}
.panel{
 background:var(--card);border:1px solid var(--line);
 border-radius:16px;padding:15px;margin:12px 0
}
.row{display:flex;justify-content:space-between;gap:10px}
.muted{color:var(--muted);font-size:13px}
.status{font-size:12px;font-weight:bold}
.pending{color:#e5ad4b}
.approved{color:#35b779}
.rejected{color:#e35b70}
.bottom{
 position:fixed;bottom:0;left:0;right:0;
 z-index:10;background:var(--card);
 border-top:1px solid var(--line);
 padding:9px 5px calc(9px + env(safe-area-inset-bottom))
}
.nav{
 display:flex;justify-content:space-around;
 max-width:550px;margin:auto
}
.nav button{
 border:0;background:none;color:var(--muted);
 font-size:12px;padding:8px
}
.nav button.active{color:var(--pink)}
.nav b{display:block;font-size:21px;margin-bottom:4px}
.order{border-bottom:1px solid var(--line);padding:12px 0}
.ok,.no{
 border:0;border-radius:10px;padding:10px;color:white;
 font-weight:bold
}
.ok{background:#208b60}.no{background:#a83e59}
.empty{
 padding:25px;text-align:center;color:var(--muted);
 border:1px dashed var(--line);border-radius:15px
}
@media(min-width:650px){
 .grid{grid-template-columns:repeat(4,1fr)}
 .visual{height:150px}
}
</style>
</head>
<body>

<header>
 <div class="top">
  <div class="logo">VIBE <span>ONLINE</span></div>
  <button class="theme" onclick="toggleTheme()">🌙 / ☀️</button>
 </div>
</header>

<main>

<section id="shop" class="page active">
 <div class="hero">
  <small>WELCOME TO VIBE ONLINE</small>
  <h1>YOUR <span>VIBE.</span></h1>
  <p>Твій стиль. Твій вибір. Твій магазин.</p>
  <button class="primary" onclick="document.getElementById('catalog').scrollIntoView()">Перейти до товарів →</button>
 </div>

 <div class="row">
  <h2 id="catalog">Каталог</h2>
  <span class="muted" id="count"></span>
 </div>

 <div class="tools">
  <input id="search" placeholder="🔎 Пошук товарів..." oninput="render()">
  <select id="category" onchange="render()">
   <option value="all">Усі</option>
   <option value="audio">Навушники</option>
   <option value="tech">Техніка</option>
   <option value="style">Аксесуари</option>
   <option value="phone">Для телефона</option>
   <option value="fashion">Взуття</option>
  </select>
 </div>

 <div class="grid" id="products"></div>
</section>

<section id="cart" class="page">
 <h2>🛒 Кошик</h2>
 <div id="cartItems"></div>
 <div class="panel">
  <div class="row"><b>Разом:</b><b id="total">0 грн</b></div>
  <button class="primary" style="width:100%;margin-top:15px" onclick="checkout()">Оформити замовлення</button>
 </div>
</section>

<section id="orders" class="page">
 <h2>Мої замовлення</h2>
 <div class="panel">
  <input id="lookup" class="field" placeholder="Твій номер телефону">
  <button class="primary" onclick="renderOrders()">Знайти</button>
 </div>
 <div id="orderList"></div>
</section>

<section id="profile" class="page">
 <h2>Мій профіль</h2>
 <div class="panel">
  <label>Ім'я</label>
  <input id="name" class="field" placeholder="Твоє ім'я">
  <label>Телефон</label>
  <input id="phone" class="field" placeholder="+380...">
  <button class="primary" onclick="saveProfile()">Зберегти</button>
 </div>
 <div class="panel">
  <h3>⚙️ Налаштування</h3>
  <button class="secondary" onclick="toggleTheme()">Змінити тему</button>
 </div>
 <div class="panel">
  <h3>🛡 Панель модерації</h3>
  <p class="muted">Демонстраційна панель керування замовленнями.</p>
  <button class="primary" onclick="showPage('admin')">Відкрити модерацію</button>
 </div>
</section>

<section id="admin" class="page">
 <div class="row">
  <h2>🛡 Модерація</h2>
  <button class="secondary" onclick="showPage('profile')">Назад</button>
 </div>
 <div class="panel">
  <span class="pending">● DEMO MODE</span>
  <p class="muted">Тут відображаються всі замовлення.</p>
 </div>
 <div id="adminOrders"></div>
</section>

</main>

<div class="bottom">
 <div class="nav">
  <button class="active" data-page="shop" onclick="showPage('shop')"><b>▦</b>Товари</button>
  <button data-page="orders" onclick="showPage('orders')"><b>▤</b>Мої замовлення</button>
  <button data-page="profile" onclick="showPage('profile')"><b>◉</b>Профіль</button>
  <button data-page="cart" onclick="showPage('cart')"><b>🛒</b>Кошик</button>
 </div>
</div>

<script>
const products=[
 {id:1,name:"Навушники білі",price:350,stock:20,cat:"audio",emoji:"🎧"},
 {id:2,name:"Кросівки Nike білі",price:850,stock:null,cat:"fashion",emoji:"👟",sizes:["38","39","40","41","42"]},
 {id:3,name:"Ігровий джойстик",price:350,stock:10,cat:"tech",emoji:"🎮"},
 {id:4,name:"Чорний годинник / ланцюжки",price:400,stock:10,cat:"style",emoji:"⌚"},
 {id:5,name:"Захисне скло",price:120,stock:40,cat:"phone",emoji:"📱",sizes:["14 Pro","14 Pro Max","15 Pro","15 Pro Max","16 Pro","16 Pro Max","17 Pro","17 Pro Max"],perSize:5},
 {id:6,name:"Чохол для iPhone",price:250,stock:40,cat:"phone",emoji:"📲",sizes:["14 Pro","14 Pro Max","15 Pro","15 Pro Max","16 Pro","16 Pro Max","17 Pro","17 Pro Max"],perSize:5},
 {id:7,name:"Парфуми",price:300,stock:10,cat:"style",emoji:"🧴"},
 {id:8,name:"Барсетка",price:350,stock:10,cat:"style",emoji:"👜"},
 {id:9,name:"Ігрові навушники",price:450,stock:10,cat:"audio",emoji:"🎧"},
 {id:10,name:"Великі навушники",price:550,stock:10,cat:"audio",emoji:"🎧"}
];

let cart=JSON.parse(localStorage.getItem("vibe_cart")||"[]");
let orders=JSON.parse(localStorage.getItem("vibe_orders")||"[]");
let profile=JSON.parse(localStorage.getItem("vibe_profile")||"{}");
let sizes=JSON.parse(localStorage.getItem("vibe_sizes")||"{}");

function save(){
 localStorage.setItem("vibe_cart",JSON.stringify(cart));
 localStorage.setItem("vibe_orders",JSON.stringify(orders));
 localStorage.setItem("vibe_sizes",JSON.stringify(sizes));
}

function available(p,size){
 if(p.perSize)return sizes[p.id+"_"+size]??5;
 return p.stock;
}

function render(){
 let q=document.getElementById("search").value.toLowerCase();
 let cat=document.getElementById("category").value;
 let list=products.filter(p=>
  p.name.toLowerCase().includes(q)&&(cat==="all"||p.cat===cat)
 );
 document.getElementById("count").textContent=list.length+" товарів";

 document.getElementById("products").innerHTML=list.map(p=>`
 <div class="product">
  <div class="visual">${p.emoji}</div>
  <div class="info">
   <h3>${p.name}</h3>
   <p>${p.stock===null?"Розміри на вибір":"В наявності: "+p.stock+" шт."}</p>
   <div class="price">${p.price} грн</div>
   ${p.sizes?`<select class="field" id="size${p.id}">
    <option value="">Оберіть модель / розмір</option>
    ${p.sizes.map(s=>`<option>${s}</option>`).join("")}
   </select>`:""}
   <button class="primary" onclick="add(${p.id})">＋ Додати</button>
  </div>
 </div>`).join("")||'<div class="empty">Товарів не знайдено</div>';
}

function add(id){
 let p=products.find(x=>x.id===id);
 let size=p.sizes?document.getElementById("size"+id).value:"";
 if(p.sizes&&!size){alert("Оберіть розмір або модель");return}
 if(available(p,size)===0){alert("Немає в наявності");return}
 let item=cart.find(x=>x.id===id&&x.size===size);
 if(item)item.qty++;
 else cart.push({id,size,qty:1});
 save();renderCart();alert("Додано до кошика!");
}

function renderCart(){
 let total=0;
 document.getElementById("cartItems").innerHTML=cart.length?cart.map((x,i)=>{
  let p=products.find(y=>y.id===x.id);
  total+=p.price*x.qty;
  return `<div class="panel">
   <div class="row"><b>${p.name}</b><b>${p.price*x.qty} грн</b></div>
   <p class="muted">${x.size||""}</p>
   <button class="secondary" onclick="quantity(${i},-1)">−</button>
   ${x.qty}
   <button class="secondary" onclick="quantity(${i},1)">＋</button>
  </div>`;
 }).join(""):'<div class="empty">Кошик порожній</div>';
 document.getElementById("total").textContent=total+" грн";
}

function quantity(i,d){
 cart[i].qty+=d;
 if(cart[i].qty<=0)cart.splice(i,1);
 save();renderCart();
}

function saveProfile(){
 profile={
  name:document.getElementById("name").value.trim(),
  phone:document.getElementById("phone").value.trim()
 };
 localStorage.setItem("vibe_profile",JSON.stringify(profile));
 alert("Профіль збережено!");
}

function checkout(){
 if(!cart.length)return alert("Кошик порожній");
 if(!profile.name||!profile.phone){
  alert("Спочатку заповни профіль");
  showPage("profile");return;
 }
 for(let x of cart){
  let p=products.find(y=>y.id===x.id);
  if(available(p,x.size)!==null&&available(p,x.size)<x.qty)
   return alert("Недостатньо товару: "+p.name);
 }
 let total=cart.reduce((a,x)=>a+products.find(p=>p.id===x.id).price*x.qty,0);
 orders.unshift({
  id:"VB"+Date.now().toString().slice(-7),
  name:profile.name,phone:profile.phone,
  items:cart.map(x=>({...x})),total,
  status:"pending",date:new Date().toLocaleString("uk-UA")
 });
 cart=[];save();renderCart();renderOrders();
 alert("Замовлення відправлено на модерацію!");
 showPage("orders");
}

function statusText(s){
 return s==="approved"?"Схвалено":s==="rejected"?"Відхилено":"Очікує модерації";
}

function orderHTML(o){
 return `<div class="panel">
  <div class="row"><b>${o.id}</b>
  <b class="${o.status}">${statusText(o.status)}</b></div>
  <p class="muted">${o.date} · ${o.name}</p>
  ${o.items.map(x=>{
   let p=products.find(y=>y.id===x.id);
   return `<p>${p.name} ${x.size||""} × ${x.qty}</p>`;
  }).join("")}
  <div class="row"><b>Разом</b><b>${o.total} грн</b></div>
 </div>`;
}

function renderOrders(){
 let lookup=document.getElementById("lookup").value.trim()||profile.phone||"";
 let list=orders.filter(o=>!lookup||o.phone===lookup);
 document.getElementById("orderList").innerHTML=
 list.length?list.map(orderHTML).join(""):'<div class="empty">Замовлень немає</div>';
}

function renderAdmin(){
 document.getElementById("adminOrders").innerHTML=orders.length?
 orders.map(o=>orderHTML(o)+
 (o.status==="pending"?`
 <div class="actions">
 <button class="ok" onclick="moderate('${o.id}','approved')">✓ Схвалити</button>
 <button class="no" onclick="moderate('${o.id}','rejected')">✕ Відхилити</button>
 </div>`:"")
 ).join(""):'<div class="empty">Замовлень поки немає</div>';
}

function moderate(id,status){
 let o=orders.find(x=>x.id===id);
 if(!o||o.status!=="pending")return;

 if(status==="approved"){
  for(let x of o.items){
   let p=products.find(y=>y.id===x.id);
   if(p.perSize){
    let key=p.id+"_"+x.size;
    let n=sizes[key]??5;
    if(n<x.qty)return alert("Недостатньо товару");
    sizes[key]=n-x.qty;
   }else if(p.stock!==null){
    if(p.stock<x.qty)return alert("Недостатньо товару");
    p.stock-=x.qty;
   }
  }
 }
 o.status=status;
 save();renderAdmin();renderOrders();render();
 alert("Статус замовлення змінено");
}

function showPage(id){
 document.querySelectorAll(".page").forEach(x=>x.classList.remove("active"));
 document.getElementById(id).classList.add("active");
 document.querySelectorAll(".nav button").forEach(x=>
  x.classList.toggle("active",x.dataset.page===id)
 );
 if(id==="cart")renderCart();
 if(id==="orders")renderOrders();
 if(id==="admin")renderAdmin();
 window.scrollTo(0,0);
}

function toggleTheme(){
 document.body.classList.toggle("light");
 localStorage.setItem("vibe_theme",
 document.body.classList.contains("light")?"light":"dark");
}

if(localStorage.getItem("vibe_theme")==="light")
 document.body.classList.add("light");

document.getElementById("name").value=profile.name||"";
document.getElementById("phone").value=profile.phone||"";

render();renderCart();renderOrders();
</script>
</body>
</html>
