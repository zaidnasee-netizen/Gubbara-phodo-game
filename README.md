<!DOCTYPE html>
<html lang="hi-Latn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<title>Gubbare Phodo</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@600;800&display=swap">
<style>
/* layout: full-screen canvas sky, HUD on top, one card for start/end */
:root{color-scheme:light;--sky:#7fd3ff;--sky2:#d9f4ff;--ink:#14305c;--card:#fff;--pink:#ff3d81}
html,body{height:100%}
body{margin:0;overflow:hidden;background:var(--sky);color:var(--ink);font-family:'Baloo 2',system-ui,sans-serif}
#wrap{position:relative;height:100%;touch-action:none;user-select:none;-webkit-user-select:none}
canvas{display:block;width:100%;height:100%}
#hud{position:absolute;top:8px;left:16px;right:16px;display:flex;justify-content:space-between;font-size:22px;font-weight:800;pointer-events:none}
#card{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:min(320px,calc(100% - 32px));box-sizing:border-box;background:var(--card);border:4px solid var(--ink);border-radius:24px;box-shadow:0 8px 0 var(--ink);padding:20px;text-align:center}
h1{margin:0;font-size:36px;line-height:1.1;color:var(--pink)}
p{font-size:17px;margin:10px 0 16px}
button{font:800 22px 'Baloo 2',system-ui,sans-serif;background:var(--pink);color:#fff;border:3px solid var(--ink);border-radius:99px;padding:8px 32px;box-shadow:0 5px 0 var(--ink);cursor:pointer}
button:active{transform:translateY(4px);box-shadow:0 1px 0 var(--ink)}
</style>
</head>
<body>
<div id="wrap">
<canvas id="c"></canvas>
<div id="hud"><span id="s">⭐ 0</span><span id="l">❤️❤️❤️</span><span id="t">⏱ 45</span></div>
<div id="card">
<h1 id="h">Gubbare Phodo!</h1>
<p id="m">Gubbare par tap karo 🎈<br>Sunehra gubbara = +5<br>Bomb 💣 ko mat chhoona!<br>Jaldi-jaldi phodo to combo milega.</p>
<button id="b">Shuru karo</button>
</div>
</div>
<script>
const c=document.getElementById('c'),x=c.getContext('2d'),$=id=>document.getElementById(id);
let W,H,balls=[],bits=[],texts=[],score=0,lives=3,time=45,on=false,spawn=0,combo=0,lastHit=0,last=performance.now(),best=0,ac;
try{best=+localStorage.getItem('gp_best')||0}catch(e){}
function size(){const d=devicePixelRatio||1;W=c.clientWidth;H=c.clientHeight;c.width=W*d;c.height=H*d;x.setTransform(d,0,0,d,0,0)}
addEventListener('resize',size);size();
const cols=['#ff3d81','#8b5cf6','#22c55e','#ff8a00','#ef4444','#2563eb'];
function beep(f,d,type){try{const o=ac.createOscillator(),g=ac.createGain();o.type=type||'triangle';o.frequency.setValueAtTime(f,ac.currentTime);o.frequency.exponentialRampToValueAtTime(f/3,ac.currentTime+d);g.gain.setValueAtTime(.2,ac.currentTime);g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}
function add(){const r=28+Math.random()*16,p=Math.random(),kind=p<.14?'bomb':p<.22?'gold':'n';
balls.push({x:r+Math.random()*(W-2*r),y:H+r*1.5,r,kind,c:kind=='gold'?'#ffc400':cols[Math.random()*cols.length|0],v:90+Math.random()*70+(45-time)*3,p:Math.random()*7})}
function draw(b){x.save();x.translate(b.x,b.y);
x.strokeStyle='#14305c';x.lineWidth=1.5;x.beginPath();x.moveTo(0,b.r*1.15);x.quadraticCurveTo(10,b.r*1.6,0,b.r*2.1);x.stroke();
if(b.kind=='bomb'){x.fillStyle='#1f2430';x.beginPath();x.arc(0,0,b.r,0,7);x.fill();x.font=b.r+'px sans-serif';x.textAlign='center';x.textBaseline='middle';x.fillText('💣',0,2)}
else{x.fillStyle=b.c;x.beginPath();x.ellipse(0,0,b.r,b.r*1.18,0,0,7);x.fill();x.fillStyle='rgba(255,255,255,.5)';x.beginPath();x.ellipse(-b.r*.35,-b.r*.45,b.r*.18,b.r*.3,.6,0,7);x.fill();
if(b.kind=='gold'){x.fillStyle='#fff';x.font=b.r+'px sans-serif';x.textAlign='center';x.textBaseline='middle';x.fillText('★',0,3)}}
x.restore()}
function hud(){$('s').textContent='⭐ '+score;$('l').textContent='❤️'.repeat(Math.max(lives,0));$('t').textContent='⏱ '+Math.ceil(Math.max(time,0))}
function say(t,px,py){texts.push({t,x:px,y:py,a:1})}
function end(){on=false;const rec=score>best;if(rec){best=score;try{localStorage.setItem('gp_best',best)}catch(e){}}
$('h').textContent=rec?'Naya record! 🏆':score>=60?'Gazab! 🔥':'Game khatam 😄';
$('m').innerHTML='Aapka score: <b>'+score+'</b><br>Best: <b>'+best+'</b>';$('b').textContent='Phir se khelo';
setTimeout(()=>$('card').hidden=false,500)}
$('b').onclick=()=>{try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();ac.resume()}catch(e){}
balls=[];bits=[];texts=[];score=0;lives=3;time=45;combo=0;spawn=0;on=true;$('card').hidden=true;hud()};
c.addEventListener('pointerdown',e=>{if(!on)return;const R=c.getBoundingClientRect(),px=e.clientX-R.left,py=e.clientY-R.top;
for(let i=balls.length-1;i>=0;i--){const b=balls[i];if(Math.hypot(px-b.x,(py-b.y)/1.15)<b.r+8){balls.splice(i,1);
for(let k=0;k<16;k++){const a=Math.random()*7,s=60+Math.random()*220;bits.push({x:b.x,y:b.y,vx:Math.cos(a)*s,vy:Math.sin(a)*s,a:1,c:b.kind=='bomb'?'#1f2430':b.c})}
if(b.kind=='bomb'){lives--;combo=0;say('BOOM! 💥',b.x,b.y);beep(120,.4,'sawtooth');if(navigator.vibrate)navigator.vibrate
