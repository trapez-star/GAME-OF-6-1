<!DOCTYPE html>
<html lang="ko"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>F1 Kart Racer 800 - Laps Vote / Overheat / Cockpit</title>
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#000;font-family:'Segoe UI',sans-serif;color:#fff;user-select:none}
canvas#gl{position:fixed;inset:0;width:100%;height:100%}
.hud{position:fixed;pointer-events:none;text-shadow:0 2px 6px #000;font-weight:800}
#speed{right:30px;bottom:24px;font-size:72px;font-style:italic;text-align:right}
#speed small{font-size:22px;margin-left:6px}
#lap{left:24px;top:18px;font-size:22px}
#rank{left:24px;top:50px;font-size:54px;font-style:italic;color:#ffd400}
#item{left:50%;top:14px;transform:translateX(-50%);width:84px;height:84px;border:4px solid #fff;border-radius:16px;background:rgba(0,0,0,.45);font-size:52px;text-align:center;line-height:84px}
#drift{left:50%;bottom:40px;transform:translateX(-50%);width:260px;height:14px;border:2px solid #fff;border-radius:8px;background:rgba(0,0,0,.4);overflow:hidden}
#driftbar{height:100%;width:0;background:#fff}
#boostg{right:30px;bottom:110px;width:300px;height:22px;border:3px solid #fff;border-radius:12px;background:rgba(0,0,0,.5);overflow:hidden}
#boostbar{height:100%;width:100%;background:linear-gradient(90deg,#00b7ff,#7af,#fff)}
#boosttxt{right:34px;bottom:136px;font-size:20px;color:#7df;letter-spacing:2px}
#heatg{right:30px;bottom:172px;width:300px;height:14px;border:2px solid #fff;border-radius:10px;background:rgba(0,0,0,.5);overflow:hidden;opacity:0;transition:opacity .2s}
#heatbar{height:100%;width:0;background:linear-gradient(90deg,#ffd400,#ff7a00,#ff1f1f)}
#heattxt{right:34px;bottom:190px;font-size:16px;color:#ffb36b;opacity:0}
#prog{left:50%;top:106px;transform:translateX(-50%);width:320px;height:10px;border:2px solid #fff;border-radius:6px;background:rgba(0,0,0,.4);overflow:hidden}
#progbar{height:100%;width:0;background:#ffd400}
#cp{left:50%;top:122px;transform:translateX(-50%);font-size:15px;color:#ffe680;white-space:nowrap}
#msg{left:0;right:0;top:30%;text-align:center;font-size:120px;font-style:italic}
#warn{left:0;right:0;top:22%;text-align:center;font-size:44px;color:#ff5a1f;font-style:italic;opacity:0;transition:opacity .4s}
#feed{right:16px;top:226px;width:260px;font-size:14px;text-align:right;line-height:1.5}
#mini{right:16px;top:16px;width:200px;height:200px;border-radius:12px;background:rgba(0,0,0,.35)}
#help{left:24px;bottom:18px;font-size:13px;font-weight:600;opacity:.92;line-height:1.55}
#keys{left:24px;bottom:96px;display:grid;grid-template-columns:repeat(3,34px);gap:4px;opacity:.9}
#keys b{display:block;height:34px;line-height:34px;text-align:center;border:2px solid #fff;border-radius:6px;background:rgba(0,0,0,.45);font-size:15px}
#keys b.on{background:#ffd400;color:#000}
#time{left:24px;top:120px;font-size:20px}
#dmg{left:24px;top:150px;font-size:18px;color:#9f9}
#net{left:24px;top:178px;font-size:14px;color:#9cf}
#camtxt{left:24px;top:200px;font-size:14px;color:#cfe}
#over{position:fixed;inset:0;background:rgba(0,0,0,.82);display:none;flex-direction:column;align-items:center;justify-content:center;text-align:center;z-index:5}
#over h1{font-size:56px;margin:0 0 10px;font-style:italic}
#over p{font-size:19px;line-height:1.65}
#flash{position:fixed;inset:0;pointer-events:none;background:radial-gradient(circle,transparent 45%,rgba(0,200,255,.55));opacity:0;transition:opacity .2s}
#boom{position:fixed;inset:0;pointer-events:none;background:radial-gradient(circle,rgba(255,200,70,.85),rgba(255,70,0,.35) 55%,transparent);opacity:0;transition:opacity .35s}
#bigboom{position:fixed;inset:0;pointer-events:none;display:none;flex-direction:column;align-items:center;justify-content:center;z-index:3;background:radial-gradient(circle,rgba(255,230,120,.55),rgba(255,70,0,.35) 50%,rgba(0,0,0,.55));text-align:center}
#bigboom .em{font-size:min(60vh,60vw);line-height:1;animation:pop 1s ease-out forwards;filter:drop-shadow(0 0 40px #ff9a00)}
#bigboom .tx{font-size:44px;font-weight:900;color:#fff;text-shadow:0 4px 12px #000;margin-top:-6vh}
@keyframes pop{0%{transform:scale(.2) rotate(-12deg);opacity:0}25%{transform:scale(1.15) rotate(4deg);opacity:1}100%{transform:scale(1.5) rotate(0);opacity:.15}}
.panel{position:fixed;inset:0;background:linear-gradient(#10151d,#1b2533);display:none;flex-direction:column;align-items:center;justify-content:center;z-index:4;overflow:auto}
.panel h1{font-size:38px;margin:0 0 6px;font-style:italic}
.coin{font-size:22px;color:#ffd400;margin:4px 0 6px;font-weight:800}
.row{display:flex;align-items:center;width:680px;max-width:92vw;background:#232f40;border-radius:12px;padding:8px 16px;margin:4px 0}
.row .nm{width:190px;font-weight:800;font-size:17px}.row .ds{font-size:12px;opacity:.7;font-weight:400}
.row .bar{flex:1;display:flex;gap:4px}.row .bar i{flex:1;height:14px;background:#3a4a60;border-radius:3px}.row .bar i.on{background:#ff3b30}
.row button{margin-left:14px;width:130px;padding:8px;border:0;border-radius:8px;background:#ffd400;font-weight:800;cursor:pointer}
.row button:disabled{background:#555;color:#999;cursor:default}
.ai{display:flex;gap:6px;flex:1}
.ai button{flex:1;margin:0;width:auto;padding:8px 0;background:#3a4a60;color:#fff;border:2px solid transparent;font-size:14px}
.ai button.sel{background:#e10600;border-color:#fff}
.step{display:flex;align-items:center;gap:12px;flex:1;justify-content:flex-end}
.step button{width:44px;margin:0;padding:8px 0;font-size:20px;background:#3a4a60;color:#fff}
.step b{min-width:92px;text-align:center;font-size:20px}
.go{margin-top:10px;padding:13px 50px;font-size:21px;font-weight:800;border:0;border-radius:12px;background:#e10600;color:#fff;cursor:pointer}
.sub{margin-top:8px;padding:9px 24px;font-size:15px;font-weight:700;border:0;border-radius:10px;background:#3a4a60;color:#fff;cursor:pointer}
.mbtn{width:460px;max-width:90vw;margin:7px 0;padding:16px;text-align:center;font-size:20px;font-weight:800;border-radius:12px;background:#2a3850;cursor:pointer;border:2px solid transparent}
.mbtn:hover{border-color:#ffd400}
.joinrow{display:flex;gap:8px;width:460px;max-width:90vw;margin:7px 0}
input{font-size:20px;padding:12px;border-radius:10px;border:2px solid #3a4a60;background:#0f1622;color:#fff;font-weight:700;outline:none}
#joinCode{flex:1;text-transform:uppercase;letter-spacing:6px;text-align:center}
#nick{width:460px;max-width:90vw;margin-bottom:10px;text-align:center}
.joinrow button{padding:0 22px;font-size:18px;font-weight:800;border:0;border-radius:10px;background:#ffd400;cursor:pointer}
#menuMsg{margin-top:10px;color:#ff8a7a;min-height:22px;font-weight:700;text-align:center}
.code{font-size:56px;letter-spacing:12px;font-weight:900;color:#ffd400;margin:2px 0}
.plist{width:480px;max-width:92vw;margin:4px 0}
.pl{display:flex;align-items:center;gap:10px;background:#232f40;border-radius:10px;padding:5px 14px;margin:3px 0;font-size:16px;font-weight:700}
.pl i{width:16px;height:16px;border-radius:50%;display:inline-block}
.pl .grow{flex:1}
.pl.empty{opacity:.35;font-weight:400}
.pl button{padding:5px 12px;border:0;border-radius:8px;background:#b3261e;color:#fff;font-weight:800;cursor:pointer}
.info{margin:6px 0;font-size:16px;opacity:.9}
</style></head><body>
<canvas id="gl"></canvas><div id="flash"></div><div id="boom"></div>
<div id="bigboom"><div class="em">💥</div><div class="tx">엔진 폭발! 3초간 정지</div></div>
<div class="hud" id="lap"></div><div class="hud" id="rank"></div><div class="hud" id="time"></div><div class="hud" id="dmg"></div><div class="hud" id="net"></div><div class="hud" id="camtxt"></div>
<div class="hud" id="item"></div><div class="hud" id="drift"><div id="driftbar"></div></div><div class="hud" id="prog"><div id="progbar"></div></div><div class="hud" id="cp"></div>
<div class="hud" id="heattxt"></div><div class="hud" id="heatg"><div id="heatbar"></div></div>
<div class="hud" id="boosttxt">BOOST ∞</div><div class="hud" id="boostg"><div id="boostbar"></div></div>
<div class="hud" id="speed"></div><div class="hud" id="msg"></div><div class="hud" id="warn"></div><div class="hud" id="feed"></div>
<canvas class="hud" id="mini" width="200" height="200"></canvas>
<div class="hud" id="keys"><i></i><b id="kW">W</b><i></i><b id="kA">A</b><b id="kS">S</b><b id="kD">D</b></div>
<div class="hud" id="help">⛏ <b>W</b> 가속 · <b>S</b> 브레이크 · <b>A/D</b> 조향 · <b>Space</b> 드리프트 · <b>Shift</b>/W 더블탭 무한 부스트 · <b>E/Q/클릭</b> 아이템 · <b>C</b> 시점 전환(바깥/안) · M 음악 · Esc 나가기<br>체크포인트 3개를 지나 정해진 바퀴를 가장 먼저 완주! · ⚠ 최고속도를 20초 이상 유지하면 엔진 폭발(3초 정지) · 벽에 세게 박으면 부품 해체</div>
<div id="over"></div>
<div class="panel" id="menu">
 <h1>🏎 F1 KART RACER</h1><div style="opacity:.7;margin-bottom:12px">친구와 코드로 함께 · 바퀴 수 투표 · 방장 설정</div>
 <input id="nick" maxlength="10" placeholder="닉네임 (최대 10자)" value="">
 <div class="mbtn" onclick="menuSolo()">🏁 혼자 하기 (바퀴 수 · AI 설정)</div>
 <div class="mbtn" onclick="hostRoom()">🏠 방 만들기 · 초대 코드 발급</div>
 <div class="joinrow"><input id="joinCode" maxlength="5" placeholder="코드 5자리"><button onclick="joinRoom()">🔑 입장</button></div>
 <div id="menuMsg"></div>
</div>
<div class="panel" id="lobby"></div>
<div class="panel" id="garage"></div>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
const $=id=>document.getElementById(id);
const PI=Math.PI,W=64,HW=W/2,WO=HW+6,WLIM=WO-2.2,sin=Math.sin,cos=Math.cos,min=Math.min,max=Math.max,rnd=Math.random;
const MAXP=8,MAXKARTS=12,HEAT_LIMIT=20,STALL_TIME=3;
let LAPS=1;
const cv=$('gl'),g=cv.getContext('2d');let CW=1,CH=1,F=500;
function resize(){cv.width=innerWidth;cv.height=innerHeight;CW=cv.width;CH=cv.height}
addEventListener('resize',resize);resize();

// ---------- 사운드 ----------
let AC=null,master,mus,eOsc,eGain,NB,step=0,nextT=0,musicOn=true;
function initAudio(){if(AC){if(AC.state==='suspended')AC.resume();return}
 try{AC=new (window.AudioContext||window.webkitAudioContext)();master=AC.createGain();master.gain.value=.55;master.connect(AC.destination);
  mus=AC.createGain();mus.gain.value=musicOn?1:0;mus.connect(master);
  NB=AC.createBuffer(1,AC.sampleRate,AC.sampleRate);const d=NB.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=rnd()*2-1;
  eOsc=AC.createOscillator();eOsc.type='sawtooth';const lp=AC.createBiquadFilter();lp.type='lowpass';lp.frequency.value=700;eGain=AC.createGain();eGain.gain.value=0;
  eOsc.connect(lp);lp.connect(eGain);eGain.connect(master);eOsc.start();
  nextT=AC.currentTime+.1;setInterval(sched,25)}catch(e){AC=null}}
function tone(f,t,d,type,v,dest){const o=AC.createOscillator(),gg=AC.createGain();o.type=type;o.frequency.value=f;
 gg.gain.setValueAtTime(0.0001,t);gg.gain.exponentialRampToValueAtTime(v,t+.006);gg.gain.exponentialRampToValueAtTime(.0005,t+d);
 o.connect(gg);gg.connect(dest||mus);o.start(t);o.stop(t+d+.02)}
function noise(t,d,v,hp,dest){const s=AC.createBufferSource();s.buffer=NB;const f=AC.createBiquadFilter();f.type='highpass';f.frequency.value=hp;
 const gg=AC.createGain();gg.gain.setValueAtTime(v,t);gg.gain.exponentialRampToValueAtTime(.0005,t+d);s.connect(f);f.connect(gg);gg.connect(dest||mus);s.start(t);s.stop(t+d+.02)}
const SP=60/148/4,CHORDS=[{r:110,m:[0,3,7,12]},{r:87.31,m:[0,4,7,12]},{r:130.81,m:[0,4,7,12]},{r:98,m:[0,4,7,12]}];
const ARP=[0,1,2,3,2,1,0,1,2,3,2,1,3,2,1,2],BASS=[0,3,6,8,11,14],LEAD=[7,0,9,0,12,0,9,7,0,0,4,0,7,9,0,0];
function playStep(s,t){const bar=Math.floor(s/16)%4,st=s%16,c=CHORDS[bar];
 if(st%4===0){const o=AC.createOscillator(),gg=AC.createGain();o.frequency.setValueAtTime(160,t);o.frequency.exponentialRampToValueAtTime(42,t+.14);
  gg.gain.setValueAtTime(.95,t);gg.gain.exponentialRampToValueAtTime(.001,t+.18);o.connect(gg);gg.connect(mus);o.start(t);o.stop(t+.2)}
 if(st===4||st===12){noise(t,.14,.5,1500);tone(190,t,.08,'triangle',.4)}
 if(st%2===0)noise(t,st%4===2?.07:.03,st%4===2?.28:.16,7000);
 if(BASS.includes(st))tone(c.r,t,SP*1.6,'sawtooth',.2);
 tone(c.r*4*Math.pow(2,c.m[ARP[st]%4]/12),t,SP*.9,'square',.05);
 if(st===0)for(const m of c.m.slice(0,3))tone(c.r*2*Math.pow(2,m/12),t,SP*14,'triangle',.05);
 if(s>=16&&LEAD[st]&&Math.floor(s/32)%2===1)tone(c.r*8*Math.pow(2,(LEAD[st]-12)/12),t,SP*1.8,'square',.06)}
function sched(){if(!AC)return;while(nextT<AC.currentTime+.2){playStep(step,nextT);nextT+=SP;step++}}
function sfxBoom(vol=1){if(!AC)return;const t=AC.currentTime;const s=AC.createBufferSource();s.buffer=NB;const f=AC.createBiquadFilter();f.type='lowpass';
 f.frequency.setValueAtTime(3000,t);f.frequency.exponentialRampToValueAtTime(70,t+.8);const gg=AC.createGain();gg.gain.setValueAtTime(vol,t);gg.gain.exponentialRampToValueAtTime(.001,t+.9);
 s.connect(f);f.connect(gg);gg.connect(master);s.start(t);s.stop(t+1);
 const o=AC.createOscillator(),g2=AC.createGain();o.frequency.setValueAtTime(150,t);o.frequency.exponentialRampToValueAtTime(28,t+.5);g2.gain.setValueAtTime(.9*vol,t);g2.gain.exponentialRampToValueAtTime(.001,t+.6);
 o.connect(g2);g2.connect(master);o.start(t);o.stop(t+.7)}
function sfxBeep(a,b){if(!AC)return;const t=AC.currentTime;tone(a,t,.08,'square',.12,master);tone(b,t+.08,.12,'square',.12,master)}
function sfxFanfare(win){if(!AC)return;const t=AC.currentTime,n=win?[523,659,784,1047,1319]:[392,330,262];n.forEach((f,i)=>tone(f,t+i*.12,.25,'square',.14,master))}
function sfxScrape(){if(!AC)return;noise(AC.currentTime,.12,.35,2500,master)}
function sfxAlarm(){if(!AC)return;const t=AC.currentTime;tone(880,t,.1,'square',.1,master);tone(660,t+.12,.1,'square',.1,master)}

// ---------- 저장 / 정비소 / AI ----------
const SAVE_KEY='f1kart800_1lap';
let save={coins:600,lv:[0,0,0,0],races:0,wins:0,ai:3,aiN:11,laps:1,cam:'out'};
try{const s=JSON.parse(localStorage.getItem(SAVE_KEY));if(s&&s.lv)save=Object.assign(save,s)}catch(e){}
if(!(save.ai>=1&&save.ai<=5))save.ai=3;
if(!(save.aiN>=0&&save.aiN<=11))save.aiN=11;
if(!(save.laps>=1&&save.laps<=5))save.laps=1;
if(save.cam!=='in')save.cam='out';
let camMode=save.cam;
const persist=()=>{try{localStorage.setItem(SAVE_KEY,JSON.stringify(save))}catch(e){}};
const UP=[{n:'엔진',d:'최고속도 +48km/h(최대 800) · 가속력 증가'},{n:'터보',d:'드리프트·아이템 부스트 지속시간 +20%'},{n:'핸들링',d:'회전력·드리프트 컨트롤 +7%'},{n:'타이어',d:'코스 밖/벽 충돌 감속 감소'}];
const AIL=[{n:'입문',spd:.76,mis:1.0,blk:0,rw:.6},{n:'쉬움',spd:.88,mis:1.0,blk:0,rw:.8},{n:'보통',spd:1.0,mis:1.0,blk:3,rw:1},{n:'어려움',spd:1.1,mis:.55,blk:2,rw:1.4},{n:'최강',spd:1.2,mis:.2,blk:2,rw:2}];
const MAXLV=5,cost=l=>400*(l+1);
let garageMode='solo';
function camRow(){return `<div class="row"><div class="nm">🎥 시점 (C 키)<div class="ds">${camMode==='in'?'차 안(운전석)':'차 바깥(추적)'}</div></div><div class="ai"><button class="${camMode==='out'?'sel':''}" onclick="setCam('out')">🚗 바깥</button><button class="${camMode==='in'?'sel':''}" onclick="setCam('in')">👤 안(운전석)</button></div></div>`}
function renderGarage(){
 let h=`<h1>🔧 GARAGE</h1><div class="coin">💰 ${save.coins} 코인 · 최고속도 ${560+48*save.lv[0]} km/h · 🏆 ${save.wins||0}승</div>`;
 UP.forEach((u,i)=>{const l=save.lv[i];h+=`<div class="row"><div class="nm">${i+1}. ${u.n}<div class="ds">${u.d}</div></div><div class="bar">${[0,1,2,3,4].map(k=>`<i class="${k<l?'on':''}"></i>`).join('')}</div>
 <button onclick="buy(${i})" ${l>=MAXLV||save.coins<cost(l)?'disabled':''}>${l>=MAXLV?'MAX':'강화 '+cost(l)}</button></div>`});
 h+=camRow();
 if(garageMode==='solo'){
  h+=`<div class="row"><div class="nm">🏁 바퀴 수<div class="ds">1~5바퀴</div></div><div class="ai">${[1,2,3,4,5].map(n=>`<button class="${save.laps===n?'sel':''}" onclick="setSoloLaps(${n})">${n}</button>`).join('')}</div></div>`;
  h+=`<div class="row"><div class="nm">🤖 AI 대수<div class="ds">0이면 AI 없이 혼자</div></div><div class="step"><button onclick="setSoloAI(-1)">−</button><b>${save.aiN===0?'AI 없음':save.aiN+'대'}</b><button onclick="setSoloAI(1)">+</button></div></div>`;
  h+=`<div class="row"><div class="nm">🤖 AI 레벨<div class="ds">${AIL[save.ai-1].n} · 속도 ×${AIL[save.ai-1].spd}</div></div><div class="ai">${AIL.map((a,i)=>`<button class="${save.ai===i+1?'sel':''}" onclick="setAI(${i+1})">${i+1}</button>`).join('')}</div></div>`}
 h+=garageMode==='solo'?`<button class="go" onclick="startSolo()">🏁 레이스 시작 (Enter)</button>`:`<button class="go" onclick="backFromGarage()">⬅ 돌아가기 (Enter)</button>`;
 h+=`<button class="sub" onclick="backFromGarage()">${garageMode==='solo'?'← 메뉴':'← 대기실'}</button>`;
 $('garage').innerHTML=h}
function buy(i){initAudio();const l=save.lv[i];if(l>=MAXLV||save.coins<cost(l))return;save.coins-=cost(l);save.lv[i]++;persist();sfxBeep(660,990);renderGarage()}
function setAI(l){initAudio();save.ai=max(1,min(5,l));persist();applyAI();sfxBeep(500,500+save.ai*120);if(state==='lobby'){broadcastLobby();renderLobby()}else renderGarage()}
function setSoloAI(d){initAudio();save.aiN=max(0,min(11,save.aiN+d));persist();sfxBeep(600,650);renderGarage()}
function setSoloLaps(n){initAudio();save.laps=n;persist();sfxBeep(600,700);renderGarage()}
function setCam(m){camMode=m;save.cam=m;persist();if(state==='garage')renderGarage();else if(state==='lobby')renderLobby()}
const LVL=save.lv,DMGU=15;
const TOP=()=>max(30,(560+48*LVL[0])/4-DMGU*player.dmg),TM=()=>1+.2*LVL[1],HM=()=>1+.07*LVL[2];

// ---------- 트랙 ----------
const ctrl=[[0,0],[350,-30],[700,0],[950,220],[820,520],[520,600],[420,850],[120,980],[-240,860],[-380,560],[-250,320],[-480,120],[-360,-180],[-120,-160]].map(p=>[p[0]*1.3,p[1]*1.3]);
function cr(p0,p1,p2,p3,t){const t2=t*t,t3=t2*t;return [0,1].map(k=>0.5*((2*p1[k])+(-p0[k]+p2[k])*t+(2*p0[k]-5*p1[k]+4*p2[k]-p3[k])*t2+(-p0[k]+3*p1[k]-3*p2[k]+p3[k])*t3))}
const dense=[];const CN=ctrl.length;
for(let i=0;i<CN;i++)for(let s=0;s<40;s++)dense.push(cr(ctrl[(i+CN-1)%CN],ctrl[i],ctrl[(i+1)%CN],ctrl[(i+2)%CN],s/40));
const cum=[0];for(let i=1;i<=dense.length;i++){const a=dense[i-1],b=dense[i%dense.length];cum.push(cum[i-1]+Math.hypot(b[0]-a[0],b[1]-a[1]))}
const total=cum[cum.length-1],N=1000,segLen=total/N;
const P=[],T=[],NM=[],Y=[];
{let j=0;for(let i=0;i<N;i++){const d=i*segLen;while(cum[j+1]<d)j++;const a=dense[j],b=dense[(j+1)%dense.length];const f=(d-cum[j])/(cum[j+1]-cum[j]);P.push({x:a[0]+(b[0]-a[0])*f,z:a[1]+(b[1]-a[1])*f})}}
for(let i=0;i<N;i++){const a=P[(i+N-2)%N],b=P[(i+2)%N];let tx=b.x-a.x,tz=b.z-a.z;const l=Math.hypot(tx,tz);tx/=l;tz/=l;T.push({x:tx,z:tz});NM.push({x:tz,z:-tx});
 Y.push(16*sin(4*PI*i/N)+9*sin(10*PI*i/N+1))}
const curv=T.map((t,i)=>{const t2=T[(i+10)%N];return Math.abs(Math.atan2(t.x*t2.z-t.z*t2.x,t.x*t2.x+t.z*t2.z))});
const outer=T.map((t,i)=>{const t2=T[(i+10)%N];return Math.sign(t.x*t2.z-t.z*t2.x)||1});
const Yf=s=>{const i=Math.floor(s)%N,f=s-Math.floor(s);return Y[i]+(Y[(i+1)%N]-Y[i])*f};
const PADS=[150,420,700,880],CPS=[250,500,750];
const ang=(a,b)=>{let d=b-a;while(d>PI)d-=2*PI;while(d<-PI)d+=2*PI;return d};
function nearest(x,z,hint){let best=1e18,bi=0;const full=hint<0;const n=full?N:101;
 for(let k=0;k<n;k++){const i=full?k:((hint-50+k)%N+N)%N;const dx=x-P[i].x,dz=z-P[i].z,d=dx*dx+dz*dz;if(d<best){best=d;bi=i}}return bi}
const latOf=(x,z,i)=>(x-P[i].x)*NM[i].x+(z-P[i].z)*NM[i].z;

// ---------- 3D 렌더 ----------
const cam={x:0,y:10,z:0,yaw:0,pitch:0,fov:70};let cY=1,sY=0,cP=1,sP=0,shakeT=0;const NEAR=0.6;
const FOGC=[110,178,120];
function tr(x,y,z){const dx=x-cam.x,dy=y-cam.y,dz=z-cam.z;const zf=dx*sY+dz*cY;return [-(dx*cY-dz*sY),dy*cP+zf*sP,zf*cP-dy*sP]}
function clipNear(p){const o=[];for(let i=0;i<p.length;i++){const a=p[i],b=p[(i+1)%p.length];const ia=a[2]>=NEAR,ib=b[2]>=NEAR;
 if(ia)o.push(a);if(ia!==ib){const t=(NEAR-a[2])/(b[2]-a[2]);o.push([a[0]+(b[0]-a[0])*t,a[1]+(b[1]-a[1])*t,NEAR])}}return o}
function poly(p,col,line){let any=false,all=true;for(const v of p){if(v[2]>=NEAR)any=true;else all=false}
 if(!any)return;if(!all)p=clipNear(p);if(p.length<3)return;
 g.fillStyle=col;g.beginPath();for(let i=0;i<p.length;i++){const v=p[i],x=CW/2+v[0]*F/v[2],y=CH/2-v[1]*F/v[2];i?g.lineTo(x,y):g.moveTo(x,y)}
 g.closePath();g.fill();if(line){g.strokeStyle=line;g.lineWidth=1;g.stroke()}}
const rgb=(c,s=1)=>`rgb(${c[0]*s|0},${c[1]*s|0},${c[2]*s|0})`;
function fog(c,z){const t=min(1,max(0,(z-350)/650));return `rgb(${(c[0]+(FOGC[0]-c[0])*t)|0},${(c[1]+(FOGC[1]-c[1])*t)|0},${(c[2]+(FOGC[2]-c[2])*t)|0})`}
const FACES=[[[1,0,0],[[1,-1,-1],[1,1,-1],[1,1,1],[1,-1,1]]],[[-1,0,0],[[-1,-1,-1],[-1,-1,1],[-1,1,1],[-1,1,-1]]],
 [[0,1,0],[[-1,1,-1],[-1,1,1],[1,1,1],[1,1,-1]]],[[0,0,1],[[-1,-1,1],[1,-1,1],[1,1,1],[-1,1,1]]],[[0,0,-1],[[-1,-1,-1],[-1,1,-1],[1,1,-1],[1,-1,-1]]]];
function addBox(out,cx,cy,cz,yaw,lx,ly,lz,sx,sy,sz,col,alpha){
 const C=cos(yaw),S=sin(yaw);const toW=(a,b,c)=>[cx+a*C+c*S,cy+b,cz-a*S+c*C];
 for(const [n,cs] of FACES){const nw=[n[0]*C+n[2]*S,n[1],-n[0]*S+n[2]*C];
  const fc=toW(lx+n[0]*sx/2,ly+n[1]*sy/2,lz+n[2]*sz/2);
  if(nw[0]*(cam.x-fc[0])+nw[1]*(cam.y-fc[1])+nw[2]*(cam.z-fc[2])<=0)continue;
  const sh=0.5+0.5*max(0,nw[0]*.35+nw[1]*.85+nw[2]*.4);
  const pts=cs.map(c=>{const w=toW(lx+c[0]*sx/2,ly+c[1]*sy/2,lz+c[2]*sz/2);return tr(w[0],w[1],w[2])});
  const d=tr(fc[0],fc[1],fc[2])[2];
  out.push({pts,d,col:alpha?`rgba(${col[0]*sh|0},${col[1]*sh|0},${col[2]*sh|0},${alpha})`:rgb(col,sh)})}}
function flush(out){out.sort((a,b)=>b.d-a.d);for(const f of out)poly(f.pts,f.col,'rgba(0,0,0,.35)');out.length=0}
const KS=1.25,BREAK=[2,3,5,6,8,9],COCKPIT_PARTS=[1,2,8,9];
function kartParts(col){const dk=[28,28,30],wh=[245,245,245];
 return [[0,.65,0,1.5,.55,4.2,col],[0,.55,3.0,.8,.4,2.4,col],[0,.35,4.0,2.8,.12,.8,col],[0,1.6,-2.2,2.4,.14,.9,col],[0,1.15,-2.1,.15,.9,.4,dk],
 [1.0,.6,-.2,.6,.45,2,dk],[-1.0,.6,-.2,.6,.45,2,dk],[0,1.2,-.3,.7,.7,.7,wh],
 [1.4,.7,2.3,.6,1.3,1.3,dk],[-1.4,.7,2.3,.6,1.3,1.3,dk],[1.45,.75,-1.9,.65,1.5,1.5,dk],[-1.45,.75,-1.9,.65,1.5,1.5,dk]]}
function drawKart(k,fl){const inside=k.isPlayer&&camMode==='in';
 const y=k.y+(k.hopY||0)+.12;const yaw=k.h+(k.visYaw||0);const parts=kartParts(k.colRGB);
 if(!inside){const C=cos(k.h),S=sin(k.h),sh=[];for(const [a,b] of [[-1.9,-3],[1.9,-3],[1.9,3.6],[-1.9,3.6]])sh.push(tr(k.x+a*C+b*S,k.y+.08,k.z-a*S+b*C));
  poly(sh,'rgba(0,0,0,.3)')}
 parts.forEach((p,i)=>{if(k.broken.has(i))return;if(inside&&!COCKPIT_PARTS.includes(i))return;addBox(fl,k.x,y,k.z,yaw,p[0]*KS,p[1]*KS,p[2]*KS,p[3]*KS,p[4]*KS,p[5]*KS,p[6])});
 if(k.boostT>0&&!inside)addBox(fl,k.x,y,k.z,yaw,0,.9*KS,-(4.5+rnd()*2.5)*KS,.9*KS,.9*KS,3.5*KS,[80,230,255]);
 flush(fl);
 if(NET.mode!=='solo'&&!k.isPlayer){const v=tr(k.x,k.y+6.5,k.z);if(v[2]>NEAR&&v[2]<700){const X=CW/2+v[0]*F/v[2],Yy=CH/2-v[1]*F/v[2];
  g.font='bold 15px sans-serif';g.textAlign='center';g.lineWidth=3;g.strokeStyle='rgba(0,0,0,.8)';g.strokeText(k.name,X,Yy);g.fillStyle=k.isAI?'#cfd8e3':'#fff';g.fillText(k.name,X,Yy);g.textAlign='left'}}}

// ---------- 레이서 ----------
const AINAMES=['Verstappen','Hamilton','Leclerc','Norris','Alonso','Russell','Sainz','Piastri','Gasly','Ocon','Albon'];
const PAL=[[225,10,0],[30,65,255],[0,210,190],[255,135,0],[255,215,0],[0,130,70],[150,210,230],[220,30,90],[255,100,0],[255,120,200],[120,60,200],[240,240,240]];
const LANES=[-24,-8,8,24];
const slots=[];for(let r=0;r<3;r++)for(let c=0;c<4;c++)slots.push({s:N-4-r*7,o:LANES[c]});
function mkKart(name,col,slot){const s=slot.s;const k={name,colRGB:col,isPlayer:false,x:P[s].x+NM[s].x*slot.o,z:P[s].z+NM[s].z*slot.o,y:Y[s],h:Math.atan2(T[s].x,T[s].z),
 speed:0,spinT:0,boostT:0,idx:s,lap:0,s:s,off:slot.o,lane:slot.o,lat:slot.o,item:null,drifting:false,driftDir:0,charge:0,hop:0,finished:false,visYaw:0,hopY:0,cornerAcc:0,aiUse:0,dmg:0,broken:new Set(),crashCd:0,inCorner:false,slip:false,wallCd:0,cp:0,remote:false,isAI:false,netId:null,tgt:null,heat:0,stallT:0,stl:false,steerVis:0,lapT:0};k.m=k.h;return k}
let player,karts=[],remotes=[],ais=[];
function soloEntries(){const n=save.aiN,total=1+n,ps=min(7,total-1);const e=[{id:0,name:'YOU',slot:ps,col:PAL[0]}];let a=1;
 for(let s=0;s<total;s++){if(s===ps)continue;e.push({id:'a'+a,name:AINAMES[a-1],slot:s,col:PAL[a%12],ai:true,n:a});a++}return e}
function applyAI(){const L=AIL[save.ai-1];for(const k of ais){k.base=k.base0*L.spd;k.mistake=k.mis0*L.mis;k.blocker=L.blk>0&&k.n%L.blk===0}}
function buildRace(entries){
 bananas.length=0;rockets.length=0;parts.length=0;debris.length=0;boxes.forEach(b=>b.t=0);
 karts=[];remotes=[];ais=[];player=null;boosting=false;sprint=false;
 for(const e of entries){const k=mkKart(e.name,e.col,slots[e.slot]);k.netId=e.id;
  if(e.ai){k.isAI=true;k.n=e.n||1;k.base0=138+k.n*2.4+rnd()*4;k.phase=rnd()*10;k.mis0=.22+rnd()*.25;
   if(NET.mode==='client')k.remote=true;else ais.push(k)}
  else if(e.id===NET.myId){k.isPlayer=true;player=k}
  else{k.remote=true}
  karts.push(k)}
 remotes=karts.filter(k=>k.remote);
 const i=karts.indexOf(player);if(i>0){karts.splice(i,1);karts.unshift(player)}
 applyAI();camH=player.h;raceT=0;over=false;$('over').style.display='none';$('msg').textContent='';$('bigboom').style.display='none';updItem();
 cam.y=player.y+6.2;cam.x=player.x-sin(camH)*14;cam.z=player.z-cos(camH)*14}
const prog=k=>k.lap*N+(k.isPlayer?k.idx:k.s);
const rankOf=k=>{let r=1;const pk=prog(k);for(const o of karts)if(o!==k&&prog(o)>pk)r++;return r};
const kartById=id=>karts.find(k=>k.netId===id);

const trees=[];
for(let n=0;n<650;n++){const i=Math.floor(rnd()*N),side=rnd()<.5?-1:1,o=side*(WO+14+rnd()*320);
 const x=P[i].x+NM[i].x*o,z=P[i].z+NM[i].z*o;let ok=true;
 for(let j=0;j<N;j+=3){const dx=P[j].x-x,dz=P[j].z-z;if(dx*dx+dz*dz<(WO+10)**2){ok=false;break}}
 if(ok){const id=nearest(x,z,-1);trees.push({x,z,idx:id,y:Y[id],sc:.8+rnd()*1.1,tone:.85+rnd()*.3})}}
const boxes=[];for(let r=0;r<6;r++){const s=90+Math.floor(r*N/6);for(const o of [-24,-12,0,12,24])boxes.push({x:P[s].x+NM[s].x*o,z:P[s].z+NM[s].z*o,idx:s,t:0})}
const bananas=[],rockets=[],parts=[],debris=[];
function spark(x,y,z,color,spd=8){if(parts.length>900)return;parts.push({x,y,z,vx:(rnd()-.5)*spd,vy:rnd()*spd*.8+2,vz:(rnd()-.5)*spd,life:.45,max:.45,c:color,sz:.35,gr:25,smoke:false})}

const FIRE=['#fff2a0','#ffcc33','#ff8a1e','#ff4a10','#d62000'];
function explode(x,y,z,big){const n=big?60:30;
 for(let i=0;i<n;i++){const a=rnd()*PI*2,b=rnd()*PI-PI/2,sp=6+rnd()*22;const life=.4+rnd()*.7;
  parts.push({x,y,z,vx:cos(a)*cos(b)*sp,vy:sin(b)*sp*.7+6,vz:sin(a)*cos(b)*sp,life,max:life,c:FIRE[Math.floor(rnd()*5)],sz:.9+rnd()*2.2,gr:-4,smoke:false})}
 for(let i=0;i<22;i++){const a=rnd()*PI*2,sp=2+rnd()*7,life=1+rnd()*1.2;
  parts.push({x,y,z,vx:cos(a)*sp,vy:3+rnd()*6,vz:sin(a)*sp,life,max:life,c:'#2a2a2a',sz:2+rnd()*3,gr:-2,smoke:true})}
 const d=Math.hypot(x-cam.x,z-cam.z);
 if(d<400)sfxBoom(d<90?1:max(.15,1-d/400));
 if(d<90){$('boom').style.opacity=min(1,.9-d/130);setTimeout(()=>$('boom').style.opacity=0,120);shakeT=max(shakeT,.7)}}
function feed(txt){const f=$('feed');f.insertAdjacentHTML('afterbegin',`<div>${txt}</div>`);while(f.children.length>4)f.removeChild(f.lastChild);setTimeout(()=>{if(f.lastChild)f.removeChild(f.lastChild)},5000)}
function breakPart(k){if(k.dmg>=BREAK.length)return;const pi=BREAK[k.dmg];k.dmg++;k.broken.add(pi);if(pi===3)k.broken.add(4);
 const pr=kartParts(k.colRGB)[pi],C=cos(k.h),S=sin(k.h);
 const wx=k.x+pr[0]*KS*C+pr[2]*KS*S,wz=k.z-pr[0]*KS*S+pr[2]*KS*C,wy=k.y+pr[1]*KS+.5;
 explode(wx,wy,wz,true);
 const mx=k.speed*sin(k.isPlayer?k.m:k.h),mz=k.speed*cos(k.isPlayer?k.m:k.h);
 for(let i=0;i<4;i++){const main=i===0,s=main?1:.35+rnd()*.3;
  debris.push({x:wx,y:wy,z:wz,vx:mx*.6+(rnd()-.5)*28,vy:10+rnd()*16,vz:mz*.6+(rnd()-.5)*28,yaw:rnd()*6,spin:(rnd()-.5)*18,gy:k.y,life:7,
   col:pr[6],sx:pr[3]*KS*s,sy:max(.25,pr[4]*KS*s),sz:pr[5]*KS*s})}
 k.speed*=.85;
 if(k.isPlayer){const w=$('warn');w.textContent=`💥 벽 충돌! 부품 해체 -60km/h (${k.dmg}/${BREAK.length})`;w.style.opacity=1;setTimeout(()=>w.style.opacity=0,1800)}
 else feed(`💥 <b>${k.name}</b> 벽 충돌! (${k.dmg}/${BREAK.length})`)}

// ---------- 엔진 과열: 최고속도 20초 유지 → 폭발 이미지 1초 + 3초 정지 ----------
function overheat(p){p.heat=0;p.stallT=STALL_TIME;p.boostT=0;if(p.drifting)endDrift(p,true);
 explode(p.x,p.y+1.6,p.z,true);explode(p.x+sin(p.h)*2,p.y+1,p.z+cos(p.h)*2,true);shakeT=1.2;
 const b=$('bigboom');b.style.display='flex';const em=b.querySelector?b.querySelector('.em'):null;if(em){em.style.animation='none';void em.offsetWidth;em.style.animation=''}
 setTimeout(()=>{b.style.display='none'},1000);feed('💥 엔진 과열 폭발! 3초간 정지')}

// ---------- 아이템 (온라인 동기화) ----------
let bid=0;
function dropBanana(k,fromNet,m){let x,z,id;
 if(fromNet){x=m.x;z=m.z;id=m.id}else{x=k.x-sin(k.h)*5;z=k.z-cos(k.h)*5;id=(NET.myId)+'-'+(++bid)}
 const ix=nearest(x,z,k.idx||0);bananas.push({id,x,z,idx:ix,y:Y[ix],life:60,owner:k});
 if(!fromNet)emit({t:'bn',id,x,z})}
function fireRocket(k,fromNet,m){let tgt,h,x,z,id;
 if(fromNet){tgt=kartById(m.target);h=m.h;x=m.x;z=m.z;id=m.id}
 else{const pk=prog(k);tgt=null;for(const o of karts)if(o!==k&&prog(o)>pk&&(!tgt||prog(o)<prog(tgt)))tgt=o;h=k.h;x=k.x;z=k.z;id=NET.myId+'-r'+(++bid)}
 rockets.push({id,x,z,idx:k.idx,y:Y[k.idx],owner:k,target:tgt,h,life:5});
 if(!fromNet)emit({t:'rk',id,owner:k.netId,target:tgt?tgt.netId:null,x,z,h})}
function hit(k){if(k.spinT>0)return;k.spinT=1.4;k.speed*=.25;k.boostT=0;if(k.drifting)endDrift(k,true)}
const tmul=k=>k.isPlayer?TM():1;
function useItem(k){if(!k||!k.item||k.spinT>0||k.stallT>0||state!=='race')return;
 if(k.item==='boost'){k.boostT=max(k.boostT,2.0*tmul(k));if(k.isPlayer)sfxBeep(500,1200)}else if(k.item==='banana')dropBanana(k);else if(k.item==='rocket')fireRocket(k);
 k.item=null;if(k.isPlayer)updItem()}
function updItem(){const el=$('item');if(player)el.textContent=player.item==='boost'?'⚡':player.item==='banana'?'🍌':player.item==='rocket'?'🚀':''}
const LV=['#fff','#3399ff','#ff8800','#ff44ff'],BT=[0,.9,1.5,2.2];
const lvl=c=>c>2.2?3:c>1.3?2:c>.6?1:0;
function endDrift(k,cancel){if(!k.drifting)return;k.drifting=false;const l=lvl(k.charge);
 if(!cancel&&l>0){k.boostT=max(k.boostT,BT[l]*TM());k.speed+=14;if(k.isPlayer){sfxBeep(700,1000+l*200);$('flash').style.opacity=1;setTimeout(()=>$('flash').style.opacity=0,300)}}k.charge=0}

// ---------- 네트워크: PeerJS 코드 방 ----------
const NET={mode:'solo',peer:null,conns:new Map(),hostConn:null,myId:0,code:'',players:[],nextId:1,sendT:0,states:{},cap:8,aiN:4,aiLv:3,votes:{}};
function nick(){const el=$('nick');const v=((el&&el.value)||'').trim();return (v||('Racer'+Math.floor(10+rnd()*89))).slice(0,10)}
function genCode(){const a='ABCDEFGHJKLMNPQRSTUVWXYZ23456789';let s='';for(let i=0;i<5;i++)s+=a[Math.floor(rnd()*a.length)];return s}
function menuMsg(t){const el=$('menuMsg');if(el)el.textContent=t||''}
function showOnly(name){for(const id of ['menu','lobby','garage']){const el=$(id);if(el&&el.style)el.style.display=(id===name)?'flex':'none'}}
function emit(m){if(NET.mode==='host')sendAll(m);else if(NET.mode==='client'&&NET.hostConn)try{NET.hostConn.send(m)}catch(e){}}
function sendAll(m,except){for(const [id,c] of NET.conns){if(id!==except)try{c.send(m)}catch(e){}}}
function resetNet(){try{if(NET.peer)NET.peer.destroy()}catch(e){}NET.mode='solo';NET.peer=null;NET.conns=new Map();NET.hostConn=null;NET.myId=0;NET.code='';NET.players=[];NET.nextId=1;NET.states={};NET.votes={}}
function showMenu(){resetNet();buildRace(soloEntries());state='menu';showOnly('menu');$('net').textContent='';menuMsg('')}
function menuSolo(){initAudio();NET.mode='solo';garageMode='solo';state='garage';renderGarage();showOnly('garage')}
function startSolo(){initAudio();if(state!=='garage'||NET.mode!=='solo')return;LAPS=save.laps;buildRace(soloEntries());showOnly('none');state='count';cd=3.99}
function backFromGarage(){if(NET.mode==='solo'){state='menu';showOnly('menu')}else{state='lobby';renderLobby();showOnly('lobby')}}
const clampAI=()=>{NET.aiN=max(0,min(MAXKARTS-NET.players.length,NET.aiN))};
// 바퀴 수 투표: 최다 득표 (동률이면 방장 표 → 작은 수)
function pickLaps(){const vc=[0,0,0,0,0,0];for(const k in NET.votes){const n=NET.votes[k];if(n>=1&&n<=5)vc[n]++}
 let best=0;for(let n=1;n<=5;n++)best=max(best,vc[n]);if(best===0)return 1;
 const tied=[];for(let n=1;n<=5;n++)if(vc[n]===best)tied.push(n);
 const hv=NET.votes[0];return tied.includes(hv)?hv:tied[0]}
function voteLaps(n){initAudio();sfxBeep(700,800);if(NET.mode==='host'){NET.votes[0]=n;broadcastLobby();renderLobby()}else if(NET.mode==='client'){NET.votes[NET.myId]=n;emit({t:'vote',n});renderLobby()}}

function hostRoom(){initAudio();if(typeof Peer==='undefined'){menuMsg('PeerJS를 불러오지 못했습니다. 인터넷 연결을 확인하세요.');return}
 menuMsg('방을 만드는 중…');resetNet();NET.mode='host';NET.myId=0;NET.code=genCode();NET.players=[{id:0,name:nick()}];NET.cap=8;NET.aiN=4;clampAI();
 const open=()=>{let peer;try{peer=new Peer('f1kart-'+NET.code)}catch(e){menuMsg('방 생성 실패');return}
  NET.peer=peer;
  peer.on('open',()=>{state='lobby';renderLobby();showOnly('lobby')});
  peer.on('error',e=>{if(e&&e.type==='unavailable-id'){NET.code=genCode();try{peer.destroy()}catch(_){}open()}else{menuMsg('연결 오류: '+(e&&e.type||e));resetNet()}});
  peer.on('connection',conn=>hostConn(conn))};
 open()}
function hostConn(conn){let id=null;
 conn.on('data',m=>{if(!m)return;
  if(m.t==='join'){
   if(state==='count'||state==='race'||state==='done'){try{conn.send({t:'busy'})}catch(e){}return}
   if(NET.players.length>=NET.cap){try{conn.send({t:'full',cap:NET.cap})}catch(e){}return}
   id=NET.nextId++;NET.conns.set(id,conn);NET.players.push({id,name:String(m.name||'Racer').slice(0,10)});clampAI();
   try{conn.send({t:'welcome',id})}catch(e){}broadcastLobby();if(state==='lobby')renderLobby();return}
  if(id===null||NET.conns.get(id)!==conn)return;
  if(m.t==='s'){NET.states[id]=m;applyState(m);return}
  if(m.t==='vote'){if(m.n>=1&&m.n<=5){NET.votes[id]=m.n;broadcastLobby();if(state==='lobby')renderLobby()}return}
  if(m.t==='fin'){const k=kartById(id);if(k)declareWin(k);return}
  if(m.t==='bn'||m.t==='bx'||m.t==='rk'){handleItemMsg(m);sendAll(m,id);return}});
 const gone=()=>{if(id===null)return;const me=id;id=null;NET.conns.delete(me);delete NET.states[me];delete NET.votes[me];NET.players=NET.players.filter(p=>p.id!==me);clampAI();
  const k=kartById(me);if(k){karts=karts.filter(o=>o!==k);remotes=remotes.filter(o=>o!==k);sendAll({t:'left',id:me})}
  broadcastLobby();if(state==='lobby')renderLobby()};
 conn.on('close',gone);conn.on('error',gone)}
function broadcastLobby(){clampAI();sendAll({t:'lobby',players:NET.players,ai:save.ai,cap:NET.cap,aiN:NET.aiN,votes:NET.votes})}
function setCap(d){if(NET.mode!=='host')return;NET.cap=max(NET.players.length,max(1,min(MAXP,NET.cap+d)));clampAI();broadcastLobby();renderLobby()}
function setAIN(d){if(NET.mode!=='host')return;NET.aiN=NET.aiN+d;clampAI();broadcastLobby();renderLobby()}
function kick(id){if(NET.mode!=='host'||state!=='lobby')return;const c=NET.conns.get(id);if(!c)return;
 try{c.send({t:'kick'})}catch(e){}
 NET.conns.delete(id);delete NET.states[id];delete NET.votes[id];NET.players=NET.players.filter(p=>p.id!==id);clampAI();
 setTimeout(()=>{try{c.close()}catch(e){}},80);
 broadcastLobby();renderLobby()}

function joinRoom(){initAudio();if(typeof Peer==='undefined'){menuMsg('PeerJS를 불러오지 못했습니다. 인터넷 연결을 확인하세요.');return}
 const code=(($('joinCode')&&$('joinCode').value)||'').trim().toUpperCase();if(code.length<4){menuMsg('코드를 입력하세요');return}
 menuMsg('입장하는 중…');resetNet();NET.mode='client';NET.code=code;
 let peer;try{peer=new Peer()}catch(e){menuMsg('연결 실패');return}NET.peer=peer;
 let joined=false;const to=setTimeout(()=>{if(!joined){menuMsg('방을 찾지 못했습니다 (코드 확인)');resetNet();state='menu'}},12000);
 peer.on('error',e=>{clearTimeout(to);menuMsg(e&&e.type==='peer-unavailable'?'해당 코드의 방이 없습니다':'연결 오류: '+(e&&e.type||e));resetNet();state='menu'});
 peer.on('open',()=>{const conn=peer.connect('f1kart-'+code,{reliable:true,serialization:'json'});NET.hostConn=conn;
  conn.on('open',()=>{conn.send({t:'join',name:nick()})});
  conn.on('data',m=>{if(m&&m.t==='welcome'){joined=true;clearTimeout(to)}clientData(m)});
  conn.on('close',()=>{if(NET.mode==='client')leaveWith('호스트와 연결이 끊어졌습니다')});
  conn.on('error',()=>{})})}
function leaveWith(msg){resetNet();buildRace(soloEntries());state='menu';showOnly('menu');$('over').style.display='none';menuMsg(msg||'')}
function clientData(m){if(!m)return;
 switch(m.t){
  case 'welcome':NET.myId=m.id;state='lobby';showOnly('lobby');NET.players=[];renderLobby();break;
  case 'full':leaveWith('방이 가득 찼습니다 (방장 설정 최대 '+(m.cap||8)+'명)');break;
  case 'busy':leaveWith('이미 레이스가 진행 중입니다');break;
  case 'kick':leaveWith('방장이 방에서 내보냈습니다');break;
  case 'lobby':NET.players=m.players;NET.aiLv=m.ai;NET.cap=m.cap;NET.aiN=m.aiN;NET.votes=m.votes||{};if(state==='lobby')renderLobby();break;
  case 'start':onStart(m);break;
  case 'S':for(const st of m.ps)applyState(st);break;
  case 'bn':case 'bx':case 'rk':handleItemMsg(m);break;
  case 'win':{const k=kartById(m.id);if(k)endRace(k);break}
  case 'back':toLobby();break;
  case 'left':{const k=kartById(m.id);if(k){karts=karts.filter(o=>o!==k);remotes=remotes.filter(o=>o!==k)}break}}}
function handleItemMsg(m){
 if(m.t==='bn'){dropBanana({idx:0,netId:null},true,m)}
 else if(m.t==='bx'){const i=bananas.findIndex(b=>b.id===m.id);if(i>=0)bananas.splice(i,1)}
 else if(m.t==='rk'){const o=kartById(m.owner);if(o)fireRocket(o,true,m)}}
function applyState(st){const k=kartById(st.id);if(!k||!k.remote)return;k.tgt=st;if(!k.seen){k.seen=true;k.x=st.x;k.z=st.z;k.y=st.y;k.h=st.h}}
function updateRemote(k,dt){const T=k.tgt;if(!T)return;const f=min(1,14*dt);
 k.x+=(T.x-k.x)*f;k.z+=(T.z-k.z)*f;k.y+=(T.y-k.y)*f;k.h+=ang(k.h,T.h)*f;k.m=T.m;k.speed=T.sp;k.boostT=T.b?1:0;k.spinT=T.sT?1:0;
 k.lap=T.lap;k.s=T.idx;k.idx=Math.floor(T.idx)%N;k.drifting=!!T.dr;k.driftDir=T.dd||0;
 k.hopY=0;k.visYaw=k.spinT>0?time*14:(k.drifting?-k.driftDir*.35:0);
 if(T.st&&!k.stl){explode(k.x,k.y+1.6,k.z,true);feed(`💥 <b>${k.name}</b> 엔진 폭발!`)}k.stl=!!T.st;
 if(k.stl&&rnd()<dt*30)parts.push({x:k.x,y:k.y+1.5,z:k.z,vx:(rnd()-.5)*3,vy:4,vz:(rnd()-.5)*3,life:1,max:1,c:'#333',sz:1.6,gr:-2,smoke:true});
 while(k.dmg<T.d)breakPart(k)}
const r2=v=>Math.round(v*100)/100;
function myState(){const p=player;return {t:'s',id:NET.myId,x:r2(p.x),z:r2(p.z),y:r2(p.y),h:r2(p.h),m:r2(p.m),sp:r2(p.speed),b:p.boostT>0?1:0,sT:p.spinT>0?1:0,d:p.dmg,lap:p.lap,idx:p.idx,dr:p.drifting?1:0,dd:p.driftDir,st:p.stallT>0?1:0}}
function aiState(a){return {id:a.netId,x:r2(a.x),z:r2(a.z),y:r2(a.y),h:r2(a.h),m:r2(a.h),sp:r2(a.speed),b:a.boostT>0?1:0,sT:a.spinT>0?1:0,d:a.dmg,lap:a.lap,idx:r2(a.s),dr:0,dd:0,st:0}}
function netTick(dt){if(NET.mode==='solo'||(state!=='race'&&state!=='count'&&state!=='done'))return;
 NET.sendT+=dt;if(NET.sendT<.05)return;NET.sendT=0;
 if(NET.mode==='client')emit(myState());
 else{const ps=[myState()];delete ps[0].t;for(const k of karts){if(k.isAI)ps.push(aiState(k))}
  for(const id in NET.states){const s=Object.assign({},NET.states[id]);delete s.t;ps.push(s)}
  sendAll({t:'S',ps})}}
function hostStart(){if(NET.mode!=='host'||state!=='lobby')return;
 clampAI();const humans=NET.players.slice(),ai=NET.aiN,total=humans.length+ai;
 const order=[];for(let i=0;i<total;i++)order.push(i);order.sort(()=>rnd()-.5);
 const entries=[];humans.forEach((p,i)=>entries.push({id:p.id,name:p.name,slot:order[i],col:PAL[i%12]}));
 for(let n=1;n<=ai;n++)entries.push({id:'a'+n,name:AINAMES[n-1],slot:order[humans.length+n-1],col:PAL[(humans.length+n-1)%12],ai:true,n});
 const msg={t:'start',entries,laps:pickLaps()};sendAll(msg);onStart(msg)}
function onStart(m){initAudio();LAPS=m.laps||1;buildRace(m.entries);showOnly('none');state='count';cd=3.99;NET.sendT=0;NET.states={}}
function toLobby(){buildRace(lobbyEntries());state='lobby';renderLobby();showOnly('lobby');$('over').style.display='none'}
function lobbyEntries(){return NET.players.length?NET.players.map((p,i)=>({id:p.id,name:p.name,slot:i,col:PAL[i%12]})):soloEntries()}
function renderLobby(){
 const host=NET.mode==='host',hum=NET.players.length,cap=NET.cap,aiN=min(NET.aiN,MAXKARTS-hum);
 let h=`<h1>🏠 대기실</h1><div style="opacity:.7">친구에게 이 코드를 알려주세요</div><div class="code">${NET.code}</div>
 <button class="sub" style="margin-top:0" onclick="copyCode()">📋 코드 복사</button><div class="plist">`;
 for(let i=0;i<MAXP;i++){const p=NET.players[i];
  if(p){const v=NET.votes[p.id];h+=`<div class="pl"><i style="background:${rgb(PAL[i%12])}"></i><span class="grow">${p.name.replace(/</g,'&lt;')}${p.id===0?' 👑':''}${p.id===NET.myId?' (나)':''}</span><span style="opacity:.8">${v?v+'바퀴 투표':'미투표'}</span>${host&&p.id!==0?`<button onclick="kick(${p.id})">❌</button>`:''}</div>`}
  else h+=i<cap?`<div class="pl empty"><i style="background:#444"></i>대기 중…</div>`:`<div class="pl empty"><i style="background:#222"></i>🔒 닫힌 자리</div>`}
 h+=`</div>`;
 const vc=[0,0,0,0,0,0];for(const k in NET.votes){const n=NET.votes[k];if(n>=1&&n<=5)vc[n]++}const mine=NET.votes[NET.myId];
 h+=`<div class="row" style="width:520px"><div class="nm" style="width:130px">🏁 바퀴 수 투표<div class="ds">현재 ${pickLaps()}바퀴</div></div><div class="ai">${[1,2,3,4,5].map(n=>`<button class="${mine===n?'sel':''}" onclick="voteLaps(${n})">${n}<br><small>${vc[n]}표</small></button>`).join('')}</div></div>`;
 h+=camRow().replace('width:680px','');
 if(host){
  h+=`<div class="row" style="width:520px"><div class="nm" style="width:170px">👥 최대 인원<div class="ds">현재 ${hum}명</div></div><div class="step"><button onclick="setCap(-1)">−</button><b>${cap}명</b><button onclick="setCap(1)">+</button></div></div>
  <div class="row" style="width:520px"><div class="nm" style="width:170px">🤖 AI 대수<div class="ds">0이면 사람끼리만</div></div><div class="step"><button onclick="setAIN(-1)">−</button><b>${aiN===0?'AI 없음':aiN+'대'}</b><button onclick="setAIN(1)">+</button></div></div>`;
  if(aiN>0)h+=`<div class="row" style="width:520px"><div class="nm" style="width:130px">AI 레벨<div class="ds">${AIL[save.ai-1].n}</div></div><div class="ai">${AIL.map((a,i)=>`<button class="${save.ai===i+1?'sel':''}" onclick="setAI(${i+1})">${i+1}</button>`).join('')}</div></div>`;
  h+=`<div class="info">총 ${hum+aiN}명 (사람 ${hum} + AI ${aiN}) · ${pickLaps()}바퀴</div><button class="go" onclick="hostStart()">🏁 레이스 시작 (Enter)</button>`}
 else{h+=`<div class="info">방장 설정 · 최대 ${cap}명 · AI ${aiN===0?'없음':aiN+'대 (Lv.'+(NET.aiLv||3)+')'} · 총 ${hum+aiN}명 · ${pickLaps()}바퀴</div><div style="margin:4px 0;font-size:17px;opacity:.85">⏳ 방장이 시작하기를 기다리는 중…</div>`}
 h+=`<button class="sub" onclick="openGarage()">🔧 정비소</button><button class="sub" onclick="showMenu()">나가기 (Esc)</button>`;
 $('lobby').innerHTML=h}
function copyCode(){try{navigator.clipboard.writeText(NET.code);feed('📋 코드 복사됨: '+NET.code)}catch(e){}}
function openGarage(){garageMode='lobby';state='garage';renderGarage();showOnly('garage')}

// ---------- 입력 ----------
let state='menu',cd=0,raceT=0,time=0,camH=0,over=false,boosting=false;
const keys={};let lastW=-1e9,sprint=false;
const nowMs=()=>(typeof performance!=='undefined'?performance.now():0);
const isInput=e=>e&&e.target&&e.target.tagName==='INPUT';
addEventListener('pointerdown',initAudio);
addEventListener('contextmenu',e=>e.preventDefault());
addEventListener('mousedown',e=>{initAudio();if(state==='race'&&(e.button===0||e.button===2))useItem(player)});
addEventListener('keydown',e=>{
 if(isInput(e)){if(e.code==='Enter'){if(e.target.id==='joinCode')joinRoom();else if(e.target.id==='nick')hostRoom()}return}
 if(!e.repeat&&(e.code==='KeyW'||e.code==='ArrowUp')){const t=nowMs();if(t-lastW<320)sprint=true;lastW=t}
 keys[e.code]=true;initAudio();
 if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space','Tab'].includes(e.code))e.preventDefault();
 if(e.code==='KeyC'&&!e.repeat){setCam(camMode==='out'?'in':'out');feed(camMode==='in'?'👤 안(운전석) 시점':'🚗 바깥 시점')}
 if(e.code==='Enter'){
  if(state==='garage'){if(garageMode==='solo')startSolo();else backFromGarage()}
  else if(state==='lobby'&&NET.mode==='host')hostStart();
  else if(state==='done'&&over){if(NET.mode==='solo')showMenu();else if(NET.mode==='host'){sendAll({t:'back'});toLobby()}}}
 if(e.code==='Escape'){if(state==='lobby'||state==='done'||state==='garage'&&garageMode==='lobby')showMenu();else if(state==='garage')backFromGarage()}
 if(e.code==='KeyM'){musicOn=!musicOn;if(mus)mus.gain.value=musicOn?1:0}
 if(state==='garage'){if(/^Digit[1-4]$/.test(e.code))buy(+e.code.slice(5)-1);
  if(garageMode==='solo'){if(e.code==='ArrowLeft'||e.code==='KeyA')setAI(save.ai-1);if(e.code==='ArrowRight'||e.code==='KeyD')setAI(save.ai+1)}}
 if(state==='race'&&['KeyE','KeyQ'].includes(e.code))useItem(player)});
addEventListener('keyup',e=>{keys[e.code]=false;if(e.code==='KeyW'||e.code==='ArrowUp')sprint=false});
const K=(...c)=>c.some(x=>keys[x]);
function keyHud(){for(const [id,c] of [['kW',['KeyW','ArrowUp']],['kA',['KeyA','ArrowLeft']],['kS',['KeyS','ArrowDown']],['kD',['KeyD','ArrowRight']]]){const el=$(id);if(el&&el.classList)el.classList.toggle('on',K(...c))}}

// ---------- 승부 ----------
function declareWin(k){if(state!=='race')return;if(NET.mode==='host')sendAll({t:'win',id:k.netId});endRace(k)}
function endRace(winner){if(state==='done')return;state='done';if(player)player.finished=true;
 const win=winner===player,r=rankOf(player),L=AIL[save.ai-1],n=karts.length;
 const rw=NET.mode==='solo'?L.rw:1;
 const reward=Math.round((win?1500:max(0,(n+1-r)*60))*rw*(n<=1?0:1)*(1+.3*(LAPS-1)));
 if(win)save.wins=(save.wins||0)+1;
 save.coins+=reward;save.races++;persist();sfxFanfare(win);
 const msg=$('msg');msg.textContent=win?'🏆 WIN!':'🏁 '+winner.name+' 우승!';msg.style.color=win?'#ffd400':'#fff';
 setTimeout(()=>{msg.textContent='';$('over').style.display='flex';over=true;
  const board=[...karts].sort((a,b)=>prog(b)-prog(a)).slice(0,8).map((k,i)=>`${i+1}. ${k.name.replace(/</g,'&lt;')}${k===player?' ◀':''}${k===winner?' 🏆':''}`).join('<br>');
  const next=NET.mode==='solo'?'<b>Enter</b> → 메뉴':NET.mode==='host'?'<b>Enter</b> → 대기실로 (모두 함께 이동)':'방장이 대기실로 이동할 때까지 기다려주세요 · Esc 나가기';
  $('over').innerHTML=`<h1>${win?'🏆 우승!':'💥 패배'}</h1><p>${win?LAPS+'바퀴를 가장 먼저 완주했습니다!':winner.name+'가 먼저 완주했습니다. 내 순위: '+r+'위 / '+n}<br>${LAPS}바퀴 · 우승 기록 ${raceT.toFixed(2)}초<br>💰 보상 +${reward} 코인 (보유 ${save.coins})<br><br>${board}<br><br>${next}</p>`},2200)}
function onLine(){const p=player;
 if(p.lap===1){p.cp=0;p.lapT=raceT;return}
 if(p.cp<CPS.length){p.lap--;const w=$('warn');w.textContent='⛔ 체크포인트를 모두 통과해야 합니다!';w.style.opacity=1;setTimeout(()=>w.style.opacity=0,1800);return}
 if(p.lap>LAPS){if(NET.mode==='client'){if(!p.finSent){p.finSent=true;emit({t:'fin'})}}else declareWin(p)}
 else{p.cp=0;const lt=raceT-p.lapT;p.lapT=raceT;feed(`🏁 LAP ${p.lap-1}/${LAPS} 완료 · ${lt.toFixed(2)}s`);sfxBeep(900,1300)}}

function updatePlayer(dt){
 const p=player;p.idx=nearest(p.x,p.z,p.idx);p.lat=latOf(p.x,p.z,p.idx);p.y=Y[p.idx];
 const stalled=p.stallT>0;if(stalled)p.stallT-=dt;
 const racing=state==='race'&&!p.finished&&!stalled;
 if(racing&&p.cp<CPS.length&&p.lap>=1&&Math.abs((((p.idx-CPS[p.cp])%N)+N+N/2)%N-N/2)<25){p.cp++;sfxBeep(800,1000);feed(`✅ 체크포인트 ${p.cp}/${CPS.length}`)}
 let steer=racing?((K('KeyA','ArrowLeft')?1:0)-(K('KeyD','ArrowRight')?1:0)):0;
 const up=racing&&K('KeyW','ArrowUp'),dn=racing&&K('KeyS','ArrowDown'),drift=racing&&K('Space');
 const wantBoost=racing&&(K('ShiftLeft','ShiftRight')||(sprint&&up))&&p.spinT<=0;
 if(wantBoost){if(!boosting)sfxBeep(500,1200);p.boostT=max(p.boostT,.25)}
 boosting=wantBoost;
 if(p.spinT>0){p.spinT-=dt;steer=0}
 const top=TOP(),onRoad=Math.abs(p.lat)<HW+2;let maxS=top;
 if(p.boostT>0){maxS=top*1.1;p.boostT-=dt}else if(!onRoad)maxS=min(top,50+8*LVL[3]+top*.15);
 if(state!=='race'&&state!=='done'){p.speed=0}
 else if(stalled){p.speed=max(0,p.speed-520*dt)}
 else if(p.spinT<=0){
  if(up||wantBoost){if(p.speed<maxS)p.speed=min(maxS,p.speed+(56*(1-p.speed/(top*1.12))+16+4*LVL[0]+(p.boostT>0?150:0))*dt)}
  else if(dn)p.speed=max(-15,p.speed-110*dt);else p.speed=max(0,p.speed-(racing?14:40)*dt);
  if(p.speed>maxS)p.speed-=(onRoad?50:140)*dt;
 }else p.speed=max(0,p.speed-30*dt);
 // 최고속도 유지 시간 측정
 if(state==='race'&&!stalled&&!p.finished){
  if(p.speed>=maxS*.95&&p.spinT<=0&&onRoad)p.heat+=dt;else if(p.speed<maxS*.85)p.heat=0;
  if(p.heat>=HEAT_LIMIT)overheat(p)}
 else if(state!=='race')p.heat=0;
 if(stalled&&rnd()<dt*40)parts.push({x:p.x,y:p.y+1.6,z:p.z,vx:(rnd()-.5)*4,vy:5,vz:(rnd()-.5)*4,life:1.2,max:1.2,c:'#333',sz:2,gr:-2,smoke:true});
 if(drift&&!p.drifting&&p.speed>60&&steer!==0&&p.spinT<=0){p.drifting=true;p.driftDir=steer;p.charge=0;p.hop=1}
 let dh;const sf=min(1,Math.abs(p.speed)/15)*(p.speed<0?-1:1),hm=HM();
 if(p.drifting){if(!drift||p.speed<40)endDrift(p);else{p.charge+=dt*(1+(steer===p.driftDir?.35:0));dh=(p.driftDir*.7+steer*.4)*1.75*hm*sf}}
 if(dh===undefined)dh=steer*2.7*hm/(1+Math.abs(p.speed)/105)*sf;
 p.steerVis+=((steer)-p.steerVis)*min(1,10*dt);
 p.h+=dh*dt;const grip=(p.drifting?2.8:9)*(1+.04*LVL[2]);p.m+=ang(p.m,p.h)*min(1,grip*dt);
 p.x+=sin(p.m)*p.speed*dt;p.z+=cos(p.m)*p.speed*dt;
 if(Math.abs(p.lat)>WLIM){const ex=p.lat-Math.sign(p.lat)*WLIM;p.x-=NM[p.idx].x*ex*1.15;p.z-=NM[p.idx].z*ex*1.15;
  if(!(p.wallCd>0)){const impact=p.speed;p.wallCd=.25;
   for(let q=0;q<10;q++)spark(p.x,p.y+1,p.z,'#ffcc33',14);sfxScrape();
   if(impact>30&&p.crashCd<=0&&state==='race'){p.crashCd=1;breakPart(p)}
   p.speed*=(.55+.03*LVL[3]);p.heat=0;if(p.drifting)endDrift(p,true)}
  const tg=Math.atan2(T[p.idx].x,T[p.idx].z);p.m+=ang(p.m,tg)*.5;p.h+=ang(p.h,tg)*.3}
 if(p.wallCd>0)p.wallCd-=dt;
 for(const pd of PADS)if(Math.abs(p.idx-(pd+4))<8&&Math.abs(p.lat)<12)p.boostT=max(p.boostT,1.2*TM());
 const prev=p._pi===undefined?p.idx:p._pi;
 if(prev>N*.8&&p.idx<N*.2){p.lap++;onLine()}else if(prev<N*.2&&p.idx>N*.8)p.lap--;p._pi=p.idx;
 p.visYaw=0;p.hopY=0;
 if(boosting&&rnd()<.6){const C=cos(p.h),S=sin(p.h);for(let s=-1;s<=1;s+=2)spark(p.x+s*.9*C-4.8*S,p.y+1.1,p.z-s*.9*S-4.8*C,rnd()<.5?'#66e0ff':'#ffffff',6)}
 if(p.drifting){p.hop=max(0,p.hop-dt*4);p.hopY=sin(p.hop*PI)*.8;p.visYaw=-p.driftDir*.35;
  const l=lvl(p.charge);if(l>0)for(let s=-1;s<=1;s+=2){const C=cos(p.h),S=sin(p.h);const a=s*1.8,b=-3.5;spark(p.x+a*C+b*S,p.y+.4,p.z-a*S+b*C,LV[l])}}
 if(p.spinT>0)p.visYaw=time*14;
}

function updateAI(a,dt){
 const L=AIL[save.ai-1];
 if(state==='race'||state==='done'){
  const i=Math.floor(a.s)%N;let tgt=a.base*(1-min(.3,curv[i]*1.2));
  const diff=prog(a)-prog(player);if(diff>60)tgt*=(save.ai>=4?.985:.97);else if(diff<-40)tgt*=(1+.03*save.ai);
  if(curv[i]>.12)a.cornerAcc+=dt;else if(curv[i]<.06&&a.cornerAcc>.7){a.boostT=max(a.boostT,min(1.6,a.cornerAcc*.9*(.5+save.ai*.15)));a.cornerAcc=0}else if(curv[i]<.06)a.cornerAcc=0;
  for(const pd of PADS)if(Math.abs(i-(pd+4))<8)a.boostT=max(a.boostT,1.2);
  if(a.boostT>0){a.boostT-=dt;tgt+=40*L.spd}if(a.spinT>0){a.spinT-=dt;tgt=0}
  if(curv[i]>.1&&!a.inCorner){a.inCorner=true;a.slip=state==='race'&&rnd()<a.mistake}
  else if(curv[i]<.05&&a.inCorner){a.inCorner=false;a.slip=false}
  if(a.slip)tgt=max(tgt,a.base*.95);
  tgt=max(a.base*.45,tgt-DMGU*a.dmg*(a.spinT>0?0:1));
  a.speed+=(tgt-a.speed)*dt*(a.spinT>0?3:1.6);a.s+=a.speed*dt/segLen;
  if(a.s>=N){a.s-=N;a.lap++;if(a.lap>LAPS&&state==='race')declareWin(a)}
  let offT=a.lane*.75+sin(time*.25+a.phase)*6,lim=HW-6,rate=1.8;
  const d2=prog(a)-prog(player);if(a.blocker&&d2>0&&d2<30)offT=player.lat;
  if(save.ai>=3)for(const b of bananas){const rel=((b.idx-i)%N+N)%N;if(rel>0&&rel<18){const bl=latOf(b.x,b.z,b.idx);if(Math.abs(bl-a.off)<4.5)offT=bl+(bl>0?-8:8)}}
  if(a.slip){offT=outer[i]*(WLIM+8);lim=WLIM+8;rate=3.2}
  a.off+=(max(-lim,min(lim,offT))-a.off)*dt*rate;
  if(Math.abs(a.off)>=WLIM){
   a.off=Math.sign(a.off)*(WLIM-1.5);
   if(a.wallCd<=0){a.wallCd=.6;for(let q=0;q<10;q++)spark(a.x,a.y+1,a.z,'#ffcc33',14);
    if(a.speed>30&&a.crashCd<=0&&state==='race'){a.crashCd=1;breakPart(a)}a.speed*=.55;a.slip=false}}
  if(a.wallCd>0)a.wallCd-=dt;
  if(a.item&&state==='race'&&time>a.aiUse){
   const smart=save.ai>=3;
   if(a.item==='boost')useItem(a);
   else if(a.item==='rocket'){const pa=prog(a);if(!smart||karts.some(o=>o!==a&&prog(o)-pa>0&&prog(o)-pa<60))useItem(a)}
   else if(a.item==='banana'){const pa=prog(a);if(!smart||karts.some(o=>o!==a&&pa-prog(o)>0&&pa-prog(o)<25))useItem(a)}
   if(a.item&&time>a.aiUse+9)useItem(a)}}
 const i=Math.floor(a.s)%N,j=(i+1)%N,f=a.s-Math.floor(a.s);
 a.x=P[i].x+(P[j].x-P[i].x)*f+NM[i].x*a.off;a.z=P[i].z+(P[j].z-P[i].z)*f+NM[i].z*a.off;
 a.h=Math.atan2(T[i].x,T[i].z);a.lat=a.off;a.idx=i;a.y=Yf(a.s);a.visYaw=a.spinT>0?time*12:0}

const sim=k=>!k.remote;
function updateWorld(dt){
 time+=dt;
 if(state==='count'){cd-=dt;const n=Math.ceil(cd);$('msg').textContent=n>0?n:'GO!';if(cd<=0){state='race';raceT=0;setTimeout(()=>{if(state==='race')$('msg').textContent=''},800)}}
 if(state==='race')raceT+=dt;
 updatePlayer(dt);ais.forEach(a=>updateAI(a,dt));remotes.forEach(k=>updateRemote(k,dt));
 netTick(dt);
 for(const k of karts){if(k.crashCd>0)k.crashCd-=dt;
  if(k.dmg>=2&&rnd()<dt*(6+k.dmg*4)){
   parts.push({x:k.x-sin(k.h)*3.5,y:k.y+1.4,z:k.z-cos(k.h)*3.5,vx:(rnd()-.5)*3,vy:3+rnd()*3,vz:(rnd()-.5)*3,life:1,max:1,c:k.dmg>=5?'#ff7a1a':'#333',sz:1+rnd()*1.5,gr:-2,smoke:k.dmg<5})}}
 for(const b of boxes){if(b.t>0){b.t-=dt;continue}
  for(const k of karts){if(!sim(k))continue;const dx=k.x-b.x,dz=k.z-b.z;if(dx*dx+dz*dz<20&&!k.item){b.t=4;const r=rnd();
   if(k.isPlayer){k.item=r<.4?'boost':r<.7?'banana':'rocket';updItem();sfxBeep(900,1400)}else{k.item=r<.4?'boost':r<.65?'banana':'rocket';k.aiUse=time+.6}break}}}
 for(let i=bananas.length-1;i>=0;i--){const b=bananas[i];b.life-=dt;let used=b.life<=0;
  if(!used)for(const k of karts){if(!sim(k))continue;const dx=k.x-b.x,dz=k.z-b.z;if(k.spinT<=0&&dx*dx+dz*dz<14){hit(k);used=true;emit({t:'bx',id:b.id});break}}
  if(used)bananas.splice(i,1)}
 for(let i=rockets.length-1;i>=0;i--){const r=rockets[i];r.life-=dt;
  if(r.target)r.h+=ang(r.h,Math.atan2(r.target.x-r.x,r.target.z-r.z))*min(1,6*dt);
  r.x+=sin(r.h)*320*dt;r.z+=cos(r.h)*320*dt;r.idx=nearest(r.x,r.z,r.idx);r.y=Y[r.idx];
  spark(r.x,r.y+1.2,r.z,'#ff8800',2);let done=r.life<=0;
  for(const k of karts){const dx=k.x-r.x,dz=k.z-r.z;if(k!==r.owner&&dx*dx+dz*dz<24){if(sim(k))hit(k);done=true;explode(k.x,k.y+1.2,k.z,false);break}}
  if(done)rockets.splice(i,1)}
 for(let a=0;a<karts.length;a++)for(let b=a+1;b<karts.length;b++){const A=karts[a],B=karts[b];let dx=A.x-B.x,dz=A.z-B.z;
  if(Math.abs(dx)>7||Math.abs(dz)>7)continue;const L=Math.hypot(dx,dz);
  if(L<4.6&&L>.01){
   dx*=(4.6-L)/L/2;dz*=(4.6-L)/L/2;const fa=B.remote?2:1,fb=A.remote?2:1;
   if(A.isPlayer){A.x+=dx*fa;A.z+=dz*fa;A.speed*=.985}else if(!A.remote)A.off+=Math.sign(dx*NM[A.idx].x+dz*NM[A.idx].z)*.25;
   if(B.isPlayer){B.x-=dx*fb;B.z-=dz*fb;B.speed*=.985}else if(!B.remote)B.off-=Math.sign(dx*NM[B.idx].x+dz*NM[B.idx].z)*.25}}
 for(let i=parts.length-1;i>=0;i--){const p=parts[i];p.life-=dt;p.vy-=p.gr*dt;p.x+=p.vx*dt;p.y+=p.vy*dt;p.z+=p.vz*dt;if(p.smoke){p.vx*=.98;p.vz*=.98}if(p.life<=0)parts.splice(i,1)}
 for(let i=debris.length-1;i>=0;i--){const d=debris[i];d.life-=dt;d.vy-=34*dt;d.x+=d.vx*dt;d.y+=d.vy*dt;d.z+=d.vz*dt;d.yaw+=d.spin*dt;
  if(d.y<d.gy+.3){d.y=d.gy+.3;d.vy*=-.35;d.vx*=.7;d.vz*=.7;d.spin*=.7;if(Math.abs(d.vy)>3)spark(d.x,d.y,d.z,'#ffaa33',8)}
  if(rnd()<dt*14&&d.life>5)parts.push({x:d.x,y:d.y,z:d.z,vx:0,vy:2,vz:0,life:.7,max:.7,c:'#444',sz:1.2,gr:-1,smoke:true});
  if(d.life<=0)debris.splice(i,1)}
 // 카메라: 바깥(추적) / 안(운전석)
 const p=player,sp=Math.abs(p.speed);
 if(shakeT>0)shakeT-=dt;
 const shake=(p.boostT>0?.35:0)+(sp>170?.15:0)+max(0,shakeT)*1.6;
 if(camMode==='in'){
  camH+=ang(camH,p.h*.85+p.m*.15)*min(1,12*dt);const fx=sin(camH),fz=cos(camH);
  cam.x=p.x+fx*1.2+(rnd()-.5)*shake*.4;cam.z=p.z+fz*1.2+(rnd()-.5)*shake*.4;cam.y+=(p.y+2.5-cam.y)*min(1,14*dt)+(rnd()-.5)*shake*.3;
  const lx=p.x+fx*60,lz=p.z+fz*60,ly=p.y+2.0;
  cam.yaw=Math.atan2(lx-cam.x,lz-cam.z);cam.pitch=Math.atan2(cam.y-ly,Math.hypot(lx-cam.x,lz-cam.z));
  const tf=78+sp*.2+(p.boostT>0?14:0);cam.fov+=(tf-cam.fov)*min(1,4*dt)}
 else{
  camH+=ang(camH,p.h*.6+p.m*.4)*min(1,5*dt);
  const fx=sin(camH),fz=cos(camH),dist=14+sp*.03,side=p.drifting?-p.driftDir*2.5:0;
  cam.x=p.x-fx*dist+cos(camH)*side+(rnd()-.5)*shake;cam.z=p.z-fz*dist-sin(camH)*side;
  cam.y+=(p.y+6.2-cam.y)*min(1,8*dt);cam.y+=(rnd()-.5)*shake;
  const lx=p.x+fx*14,lz=p.z+fz*14,ly=p.y+1.5;
  cam.yaw=Math.atan2(lx-cam.x,lz-cam.z);cam.pitch=Math.atan2(cam.y-ly,Math.hypot(lx-cam.x,lz-cam.z));
  const tf=68+sp*.19+(p.boostT>0?14:0);cam.fov+=(tf-cam.fov)*min(1,4*dt)}
 if(eOsc){eOsc.frequency.value=45+sp*1.9+(p.boostT>0?40:0);eGain.gain.value=state==='race'||state==='count'?(.035+min(.05,sp*.0003)):0}
 hud()}

const OFF=[-130,-(HW+2),-HW,-12,-.25,.25,12,HW,HW+2,130],RB=-6,RF=200,WH=3.6;
function drawCockpit(){
 // 운전석 오버레이: 대시보드 + 핸들
 const w=CW,h=CH,steer=player.steerVis||0;
 g.fillStyle='#14161b';g.beginPath();g.moveTo(0,h);g.lineTo(0,h*.88);g.quadraticCurveTo(w*.5,h*.80,w,h*.88);g.lineTo(w,h);g.closePath();g.fill();
 g.fillStyle='#22262e';g.beginPath();g.moveTo(0,h*.9);g.quadraticCurveTo(w*.5,h*.82,w,h*.9);g.lineTo(w,h*.93);g.quadraticCurveTo(w*.5,h*.85,0,h*.93);g.closePath();g.fill();
 // 사이드 미러 프레임
 g.fillStyle='rgba(10,12,16,.85)';g.fillRect(0,h*.34,w*.06,h*.5);g.fillRect(w*.94,h*.34,w*.06,h*.5);
 // 핸들
 g.save();g.translate(w/2,h*1.03);g.rotate(steer*-.9);const R=h*.2;
 g.lineWidth=h*.035;g.strokeStyle='#0c0d10';g.beginPath();g.arc(0,0,R,PI*1.08,PI*1.92);g.stroke();
 g.strokeStyle='#3a3f4a';g.lineWidth=h*.012;g.beginPath();g.arc(0,0,R*.98,PI*1.1,PI*1.9);g.stroke();
 g.strokeStyle='#e10600';g.lineWidth=h*.012;g.beginPath();g.moveTo(0,-R*1.02);g.lineTo(0,-R*.88);g.stroke();
 g.fillStyle='#191b21';g.fillRect(-R*.9,-R*.25,R*1.8,R*.28);g.restore();
 if(player.stallT>0){g.fillStyle='rgba(255,60,0,.18)';g.fillRect(0,0,w,h)}}
function render(){
 cY=cos(cam.yaw);sY=sin(cam.yaw);cP=cos(cam.pitch);sP=sin(cam.pitch);F=(CH/2)/Math.tan(cam.fov*PI/360);
 const hor=max(0,min(CH,CH/2-F*Math.tan(cam.pitch)));
 const gr=g.createLinearGradient(0,0,0,hor);gr.addColorStop(0,'#2f7fd8');gr.addColorStop(1,'#bfe6ff');g.fillStyle=gr;g.fillRect(0,0,CW,CH);
 for(let k=0;k<24;k++){const a=k*PI/12,w=PI/24*1.5,h=160+((k*37)%5)*70,D=3500;
  poly([tr(cam.x+sin(a-w)*D,-120,cam.z+cos(a-w)*D),tr(cam.x+sin(a)*D,h-120,cam.z+cos(a)*D),tr(cam.x+sin(a+w)*D,-120,cam.z+cos(a+w)*D)],'#8aa6c8')}
 g.fillStyle=rgb(FOGC);g.fillRect(0,hor,CW,CH-hor);
 const ci=player.idx,rows={},walls={};
 for(let n=RB;n<=RF;n++){const i=((ci+n)%N+N)%N;rows[n]=OFF.map(o=>tr(P[i].x+NM[i].x*o,Y[i],P[i].z+NM[i].z*o));
  walls[n]=[tr(P[i].x+NM[i].x*WO,Y[i],P[i].z+NM[i].z*WO),tr(P[i].x+NM[i].x*WO,Y[i]+WH,P[i].z+NM[i].z*WO),
            tr(P[i].x-NM[i].x*WO,Y[i],P[i].z-NM[i].z*WO),tr(P[i].x-NM[i].x*WO,Y[i]+WH,P[i].z-NM[i].z*WO)]}
 // 카트는 가까운 도로 구간이 모두 그려진 뒤(3칸 앞당겨) 그려서 바퀴가 도로에 잘리지 않게 함
 const buckets={};const put=(idx,fn,off=0)=>{const rel0=((idx-ci)%N+N+N/2)%N-N/2;if(rel0<RB||rel0>RF)return;const rel=max(RB,rel0-off);(buckets[rel]||(buckets[rel]=[])).push(fn)};
 for(const t of trees)put(t.idx,()=>drawTree(t));
 for(const b of boxes)if(b.t<=0)put(b.idx,()=>drawItemBox(b));
 for(const b of bananas)put(b.idx,()=>drawBanana(b));
 for(const r of rockets)put(r.idx,()=>drawRocket(r));
 for(const k of karts)put(k.idx,()=>drawKart(k,[]),3);
 const q=(n,i0,i1,col,line)=>{const A=rows[n],B=rows[n+1];poly([A[i0],A[i1],B[i1],B[i0]],col,line)};
 for(let n=RF-1;n>=RB;n--){const i=((ci+n)%N+N)%N,zz=rows[n][4][2];
  const gc=Math.floor(i/8)%2?[74,154,58]:[66,142,52];const gs=fog(gc,zz);
  q(n,0,1,gs,gs);q(n,8,9,gs,gs);
  const cc=Math.floor(i/3)%2?[225,16,16]:[255,255,255];q(n,1,2,fog(cc,zz));q(n,7,8,fog(cc,zz));
  const rc=Math.floor(i/6)%2?[72,72,78]:[84,84,90];
  let road=i<4?fog(i%2?[240,240,240]:[20,20,20],zz):fog(rc,zz);
  if(CPS.some(c=>i>=c&&i<c+2))road=fog([255,235,90],zz);
  q(n,2,7,road,road);
  if(PADS.some(p=>i>=p&&i<p+8))q(n,3,6,fog(Math.floor(i/2)%2?[255,204,0]:[255,119,0],zz));
  else if(Math.floor(i/5)%2)q(n,4,5,fog([240,240,240],zz));
  const wc=Math.floor(i/4)%2?[215,25,25]:[240,240,240],wcs=fog(wc,zz),A=walls[n],B=walls[n+1];
  poly([A[0],A[1],B[1],B[0]],wcs,wcs);poly([A[2],A[3],B[3],B[2]],wcs,wcs);
  const bl=buckets[n];if(bl)for(const fn of bl)fn()}
 if(debris.length){const fl=[];for(const d of debris){if((d.x-cam.x)**2+(d.z-cam.z)**2>500*500)continue;addBox(fl,d.x,d.y,d.z,d.yaw,0,0,0,d.sx,d.sy,d.sz,d.col)}flush(fl)}
 for(const p of parts){const v=tr(p.x,p.y,p.z);if(v[2]<NEAR)continue;const s=p.sz*F/v[2],X=CW/2+v[0]*F/v[2],Yy=CH/2-v[1]*F/v[2];
  g.globalAlpha=max(0,min(1,p.life/p.max))*(p.smoke?.55:1);g.fillStyle=p.c;
  if(p.smoke){g.beginPath();g.arc(X,Yy,s*(1.4-p.life/p.max*.4),0,7);g.fill()}else g.fillRect(X-s/2,Yy-s/2,s,s)}
 g.globalAlpha=1;
 const kmh=player.speed*4;if(kmh>450||player.boostT>0){const a=min(.6,(kmh-430)/450+(player.boostT>0?.2:0));g.strokeStyle=`rgba(255,255,255,${a})`;g.lineWidth=2;
  for(let i=0;i<34;i++){const t=rnd()*PI*2,r1=CH*.32+rnd()*CH*.2,r2=r1+40+kmh*.25;g.beginPath();g.moveTo(CW/2+cos(t)*r1*1.5,CH/2+sin(t)*r1);g.lineTo(CW/2+cos(t)*r2*1.5,CH/2+sin(t)*r2);g.stroke()}}
 if(camMode==='in'&&(state==='race'||state==='count'||state==='done'))drawCockpit()
}
function drawTree(t){const b=tr(t.x,t.y,t.z);if(b[2]<2)return;const u=F/b[2]*t.sc,X=CW/2+b[0]*F/b[2],Y0=CH/2-b[1]*F/b[2];
 if(X<-200||X>CW+200)return;const z=b[2];
 g.fillStyle=fog([107,68,35],z);g.fillRect(X-1.2*u,Y0-7*u,2.4*u,7*u);
 for(let l=0;l<3;l++){g.fillStyle=fog([31*t.tone|0,(107+l*14)*t.tone|0,42*t.tone|0],z);g.beginPath();
  g.moveTo(X-(8-l*1.8)*u,Y0-(6+l*7)*u);g.lineTo(X+(8-l*1.8)*u,Y0-(6+l*7)*u);g.lineTo(X,Y0-(16+l*7)*u);g.fill()}}
function drawItemBox(b){const fl=[];addBox(fl,b.x,Y[b.idx]+2.2+sin(time*3)*.4,b.z,time*2,0,0,0,2.6,2.6,2.6,[70,220,255],.75);flush(fl)}
function drawBanana(b){const fl=[];addBox(fl,b.x,b.y+.4,b.z,time,0,0,0,1.8,.8,1.2,[255,224,0]);flush(fl)}
function drawRocket(r){const fl=[];addBox(fl,r.x,r.y+1.4,r.z,r.h,0,0,0,.9,.9,3.4,[230,40,40]);flush(fl)}

function lapFrac(k){const base=k.isPlayer?k.idx:k.s;return min(1,max(0,((k.lap-1)*N+base)/(LAPS*N)))}
function hud(){const p=player;keyHud();
 $('speed').innerHTML=Math.round(max(0,p.speed)*4)+'<small>km/h</small>';$('speed').style.color=p.boostT>0?'#33ddff':'#fff';
 const lapNow=min(max(p.lap,1),LAPS);
 $('lap').textContent=(NET.mode==='solo'?'🏁 ':'🌐 코드 '+NET.code+' · ')+'LAP '+lapNow+' / '+LAPS+(NET.mode==='solo'?' · AI '+(karts.length-1)+'대 Lv.'+save.ai:' · 총 '+karts.length+'명');
 $('rank').textContent=rankOf(p)+'위 / '+karts.length;
 $('time').textContent=raceT.toFixed(2)+'s';
 $('progbar').style.width=(lapFrac(p)*100)+'%';$('cp').textContent='체크포인트 '+min(p.cp,CPS.length)+' / '+CPS.length+(p.cp>=CPS.length?(p.lap>=LAPS?' → 결승선으로!':' → 다음 바퀴로!'):'');
 $('boostbar').style.filter=boosting?'brightness(1.6) saturate(1.5)':'none';$('boosttxt').textContent=boosting?'🔥 SPRINT BOOST ∞ ON':'BOOST ∞  (Shift / W×2)';
 const hv=p.stallT>0?1:p.heat/HEAT_LIMIT;const showHeat=p.stallT>0||p.heat>5;
 $('heatg').style.opacity=showHeat?1:0;$('heattxt').style.opacity=showHeat?1:0;$('heatbar').style.width=(min(1,hv)*100)+'%';
 $('heattxt').textContent=p.stallT>0?`💥 엔진 정지 ${p.stallT.toFixed(1)}s`:`🌡 엔진 과열 ${p.heat.toFixed(0)} / ${HEAT_LIMIT}s — 속도를 줄이세요!`;
 if(p.heat>HEAT_LIMIT-5&&state==='race'&&Math.floor(p.heat*2)!==Math.floor((p.heat-.05)*2))sfxAlarm();
 $('dmg').textContent=p.dmg?`🔧 파손 ${p.dmg}/${BREAK.length} · 최고속도 -${p.dmg*60}km/h`:'🔧 차량 상태 양호 (벽 조심!)';$('dmg').style.color=p.dmg>=4?'#ff6a4a':p.dmg?'#ffcc66':'#9f9';
 $('net').textContent=NET.mode==='solo'?'':(NET.mode==='host'?'👑 방장':'🔗 참가자')+' · 접속 '+NET.players.length+'/'+NET.cap;
 $('camtxt').textContent=camMode==='in'?'👤 안(운전석) 시점 · C':'🚗 바깥 시점 · C';
 const l=lvl(p.charge);$('driftbar').style.width=(p.drifting?min(100,p.charge/2.2*100):0)+'%';$('driftbar').style.background=LV[l];
 drawMini()}
let mnx=1e9,mxx=-1e9,mnz=1e9,mxz=-1e9;P.forEach(p=>{mnx=min(mnx,p.x);mxx=max(mxx,p.x);mnz=min(mnz,p.z);mxz=max(mxz,p.z)});
const msc=170/max(mxx-mnx,mxz-mnz),mini=$('mini').getContext('2d');
function drawMini(){mini.clearRect(0,0,200,200);mini.strokeStyle='#fff';mini.lineWidth=3;mini.beginPath();
 P.forEach((q,i)=>{const x=15+(q.x-mnx)*msc,y=15+(q.z-mnz)*msc;i?mini.lineTo(x,y):mini.moveTo(x,y)});mini.closePath();mini.stroke();
 CPS.forEach((c,ci)=>{mini.fillStyle=player.cp>ci?'#7f7':'#ffe14d';mini.fillRect(15+(P[c].x-mnx)*msc-3,15+(P[c].z-mnz)*msc-3,6,6)});
 karts.forEach(k=>{mini.fillStyle=rgb(k.colRGB);mini.beginPath();mini.arc(15+(k.x-mnx)*msc,15+(k.z-mnz)*msc,k.isPlayer?6:3.5,0,7);mini.fill();if(k.isPlayer){mini.strokeStyle='#fff';mini.lineWidth=2;mini.stroke()}})}

buildRace(soloEntries());showOnly('menu');
let last=performance.now();
function loop(now){const dt=min(.04,(now-last)/1000);last=now;updateWorld(dt);render();requestAnimationFrame(loop)}
requestAnimationFrame(loop);
</script></body></html>
