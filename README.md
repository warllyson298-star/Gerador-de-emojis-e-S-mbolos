# Gerador-de-emojis-e-S-mbolos
Gere seu nome pra seu jogo favorito.
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gerador Supremo de Emojis e Símbolos</title>
<style>
body {
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
  background: radial-gradient(ellipse at bottom, #1b2735 0%, #090a0f 100%);
  color: #fff;
  overflow-x: hidden;
}
canvas { position: fixed; top:0; left:0; z-index:0; }
h1 { text-align: center; margin:20px 0; position:relative; z-index:2; }
.container { position:relative; z-index:2; display:flex; flex-direction:column; align-items:center; width:100%; margin-bottom:50px; }
input, select, button { padding:10px; margin:5px; font-size:16px; border-radius:8px; border:none; outline:none; position:relative; z-index:2; }
select,input { min-width:220px; }
button { cursor:pointer; background-color:#4CAF50; color:white; transition:0.3s; }
button:hover { background-color:#45a049; }
#resultado { margin-top:20px; font-size:28px; font-weight:bold; text-align:center; word-break:break-word; min-height:50px; }
#copiarBtn { background-color:#2196F3; }
#copiarBtn:hover { background-color:#0b7dda; }
#apagarBtn { background-color:#f44336; }
#apagarBtn:hover { background-color:#da190b; }
#categorias { margin-top:20px; display:flex; flex-wrap:wrap; justify-content:center; max-width:95%; }
.categoriaBtn { background:rgba(255,255,255,0.1); margin:3px; padding:8px 12px; border-radius:6px; cursor:pointer; font-size:16px; transition:0.2s; }
.categoriaBtn:hover { background:rgba(255,255,255,0.3); }
#simbolos { margin-top:10px; display:flex; flex-wrap:wrap; justify-content:center; max-width:95%; max-height:400px; overflow-y:auto; padding:5px; border:1px solid rgba(255,255,255,0.2); border-radius:8px; background: rgba(0,0,0,0.2);}
.simbolo { background:rgba(255,255,255,0.1); margin:3px; padding:8px 12px; border-radius:6px; cursor:pointer; font-size:22px; transition:0.2s; }
.simbolo:hover { background:rgba(255,255,255,0.3); }
#busca-container { position:relative; width:95%; max-width:400px; margin-top:10px; }
#busca { padding:8px 35px 8px 10px; width:100%; border-radius:6px; border:none; outline:none; font-size:16px; }
#busca::placeholder { color: #aaa; }
#busca-lupa { position:absolute; right:10px; top:50%; transform:translateY(-50%); pointer-events:none; font-size:18px; color:#aaa; }
</style>
</head>
<body>
<h1>Gerador Supremo de Emojis e Símbolos</h1>
<div class="container">
<input type="text" id="nome" placeholder="Digite seu texto aqui" autofocus>
<select id="estilo">
<option value="fancy">𝓕𝓪𝓷𝓬𝔂</option>
<option value="bold">𝗕𝗼𝗹𝗱</option>
<option value="italic">𝑰𝒕𝒂𝒍𝒊𝒄</option>
<option value="script">𝓢𝓬𝓻𝓲𝓹𝓽</option>
<option value="underline">̲U̲n̲d̲e̲r̲l̲i̲n̲e̲</option>
<option value="invisible">Espaço Invisível</option>
<option value="subscript">Subescrito</option>
<option value="superscript">Sobrescrito</option>
</select>
<button onclick="gerarNome()">Gerar</button>
<div id="resultado"></div>
<button id="copiarBtn" onclick="copiarTexto()">Copiar</button>
<button id="apagarBtn" onclick="apagarUltimo()">Apagar Último</button>

<div id="busca-container">
<input type="text" id="busca" placeholder="Buscar símbolo/emoji...">
<span id="busca-lupa">🔍</span>
</div>

<div id="categorias"></div>
<div id="simbolos"></div>
</div>
<canvas id="stars"></canvas>

<script>
// Letras bonitas e sub/superscrito
const estilos = {
fancy: {"A":"𝓐","B":"𝓑","C":"𝓒","D":"𝓓","E":"𝓔","F":"𝓕","G":"𝓖","H":"𝓗","I":"𝓘","J":"𝓙","K":"𝓚","L":"𝓛","M":"𝓜","N":"𝓝","O":"𝓞","P":"𝓟","Q":"𝓠","R":"𝓡","S":"𝓢","T":"𝓣","U":"𝓤","V":"𝓥","W":"𝓦","X":"𝓧","Y":"𝓨","Z":"𝓩","a":"𝓪","b":"𝓫","c":"𝓬","d":"𝓭","e":"𝓮","f":"𝓯","g":"𝓰","h":"𝓱","i":"𝓲","j":"𝓳","k":"𝓴","l":"𝓵","m":"𝓶","n":"𝓷","o":"𝓸","p":"𝓹","q":"𝓺","r":"𝓻","s":"𝓼","t":"𝓽","u":"𝓾","v":"𝓿","w":"𝔀","x":"𝔁","y":"𝔂","z":"𝔃"},
bold:{}, italic:{}, script:{}, underline:{}, invisible:{}, 
subscript: {"0":"₀","1":"₁","2":"₂","3":"₃","4":"₄","5":"₅","6":"₆","7":"₇","8":"₈","9":"₉","a":"ₐ","e":"ₑ","h":"ₕ","i":"ᵢ","j":"ⱼ","k":"ₖ","l":"ₗ","m":"ₘ","n":"ₙ","o":"ₒ","p":"ₚ","r":"ᵣ","s":"ₛ","t":"ₜ","u":"ᵤ","v":"ᵥ","x":"ₓ"},
superscript: {"0":"⁰","1":"¹","2":"²","3":"³","4":"⁴","5":"⁵","6":"⁶","7":"⁷","8":"⁸","9":"⁹","a":"ᵃ","b":"ᵇ","c":"ᶜ","d":"ᵈ","e":"ᵉ","f":"ᶠ","g":"ᵍ","h":"ʰ","i":"ⁱ","j":"ʲ","k":"ᵏ","l":"ˡ","m":"ᵐ","n":"ⁿ","o":"ᵒ","p":"ᵖ","r":"ʳ","s":"ˢ","t":"ᵗ","u":"ᵘ","v":"ᵛ","x":"ˣ"}
};

// Categorias e símbolos (exemplo com centenas de emojis e bandeiras)
const categorias = {
Espacos:["( )","(  )","(     )"],
Rostos:["😀","😃","😄","😁","😆","😅","😂","🤣","🥰","😍","🤩","😘","😗","😚","😙","😋","😛","😜","🤪","🤨","😎","🥳"],
Gestos:["👍","👎","👊","✊","🤛","🤜","🤞","✌","🤟","🤘","👌","👈","👉","👆","👇","☝","✋","🤚","🖐","🖖","🙏"],
Animais:["🐶","🐱","🐭","🐹","🐰","🦊","🐻","🐼","🐨","🐯","🦁","🐮","🐷","🐸","🐵","🦄","🐝","🐞","🐌","🦋","🐢","🐍"],
Comida:["🍏","🍎","🍐","🍊","🍋","🍌","🍉","🍇","🍓","🫐","🍈","🍒","🍑","🥭","🍍","🥥","🥝","🍅","🍆","🥑","🥦","🥬"],
Transporte:["🚗","🚕","🚙","🚌","🚎","🏎","🚓","🚑","🚒","🚐","🚚","🚛","🚜","🛴","🛵","🏍","✈","🚀","🚁","🛸","🚤"],
Objetos:["⌚","📱","💻","🖥","🖨","🕹","🎮","🖱","🖲","💡","🔦","🕯","🛢","🛎","🧰","🔧","🪛","🔨","⛏","⚒"],
Simbolos:["★","☆","✦","✧","☀","☁","☂","☾","☽","❤","💛","💚","💙","💜","🖤","∞","⚡","☯","♻","⚠","⚜","✝","☪","☮","☯"],
Esportes:["⚽","🏀","🏈","🎾","🏐","🏉","🎱","🏓","🏸","🥏","⛳","🏹","🎣","🤿","🥊","🥋","🏋️","🚴","🏄","🏊"],
Bandeiras:["🇧🇷","🇺🇸","🇯🇵","🇰🇷","🇫🇷","🇩🇪","🇮🇹","🇨🇦","🇦🇺","🇬🇧","🇨🇳","🇷🇺","🇲🇽","🇪🇸","🇮🇳","🏳️‍🌈","🏴‍☠️","🏳️","🏴"],
Numeros:["0","1","2","3","4","5","6","7","8","9","¹","²","³","⁴","⁵","⁶","⁷","⁸","⁹","⁰"]
};

// Criar botões de categoria
const categoriasDiv = document.getElementById('categorias');
const simbolosDiv = document.getElementById('simbolos');
Object.keys(categorias).forEach(cat=>{
  const btn=document.createElement('button');
  btn.classList.add('categoriaBtn');
  btn.innerText=cat;
  btn.onclick=()=>mostrarSimbolos(cat);
  categoriasDiv.appendChild(btn);
});

function mostrarSimbolos(cat){
  simbolosDiv.innerHTML='';
  categorias[cat].forEach(s=>{
    const span=document.createElement('span');
    span.classList.add('simbolo');
    // Copiar invisível sem parênteses
    if(cat==="Espacos"){
      let invisible = s.replace(/\(|\)/g,'');
      span.onclick=()=>document.getElementById('resultado').innerText+=invisible;
    } else {
      span.onclick=()=>document.getElementById('resultado').innerText+=s;
    }
    span.innerText=s;
    simbolosDiv.appendChild(span);
  });
}

// Busca de símbolos
document.getElementById('busca').addEventListener('input',function(){
  const valor=this.value.toLowerCase();
  simbolosDiv.querySelectorAll('.simbolo').forEach(s=>{
    s.style.display = s.innerText.toLowerCase().includes(valor) ? 'inline-block' : 'none';
  });
});

function gerarNome(){
  const nome=document.getElementById('nome').value;
  const estiloSelecionado=document.getElementById('estilo').value;
  let resultado='';
  if(estiloSelecionado==='underline'){
    for(let letra of nome) resultado+=letra+'\u0332';
  } else if(estiloSelecionado==='invisible'){
    resultado='\u2800'.repeat(nome.length);
  } else {
    for(let letra of nome) resultado+=estilos[estiloSelecionado][letra]||letra;
  }
  document.getElementById('resultado').innerText=resultado;
}

function copiarTexto(){
  navigator.clipboard.writeText(document.getElementById('resultado').innerText)
  .then(()=>alert('Texto copiado!'));
}

function apagarUltimo(){
  const resultado=document.getElementById('resultado');
  resultado.innerText=[...resultado.innerText].slice(0,-1).join('');
}

// Fundo estrelado
const canvas=document.getElementById('stars');
const ctx=canvas.getContext('2d');
let w,h,stars=[];
function resize(){
  w=canvas.width=window.innerWidth;
  h=canvas.height=window.innerHeight;
  stars=[];
  for(let i=0;i<300;i++) stars.push({x:Math.random()*w,y:Math.random()*h,r:Math.random()*1.5});
}
window.addEventListener('resize',resize);
resize();
function draw(){
  ctx.clearRect(0,0,w,h);
  ctx.fillStyle='#fff';
  stars.forEach(s=>{
    ctx.beginPath();
    ctx.arc(s.x,s.y,s.r,0,Math.PI*2);
    ctx.fill();
    s.y-=0.3;
    if(s.y<0) s.y=h;
  });
  requestAnimationFrame(draw);
}
draw();
</script>
</body>
</html>
