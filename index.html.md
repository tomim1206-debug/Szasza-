# index.html  
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Alexandra 💖 Valentine</title>  
  
<style>  
body {  
  margin: 0;  
  height: 100vh;  
  background: linear-gradient(135deg, #ffd6e8, #fff);  
  display: flex;  
  justify-content: center;  
  align-items: center;  
  font-family: 'Comic Sans MS', cursive;  
  overflow: hidden;  
}  
  
.container {  
  text-align: center;  
  max-width: 400px;  
  padding: 20px;  
}  
  
.bunny {  
  font-size: 100px;  
  position: relative;  
}  
  
.hearts {  
  position: absolute;  
  top: -30px;  
  left: 50%;  
  transform: translateX(-50%);  
  font-size: 26px;  
  animation: float 2s infinite alternate;  
}  
  
@keyframes float {  
  from { transform: translate(-50%, 0); }  
  to { transform: translate(-50%, -15px); }  
}  
  
h1 {  
  color: #ff4d6d;  
  font-size: 24px;  
  margin: 20px 0;  
}  
  
.buttons {  
  margin-top: 30px;  
  position: relative;  
  height: 150px;  
}  
  
button {  
  padding: 18px 32px;  
  font-size: 20px;  
  border: none;  
  border-radius: 40px;  
  cursor: pointer;  
  position: absolute;  
  width: 130px;  
}  
  
#yes {  
  left: 8%;  
  background: #ff4d6d;  
  color: white;  
}  
  
#no {  
  right: 8%;  
  background: #999;  
  color: white;  
}  
  
.confetti, .heart {  
  position: fixed;  
  top: -10px;  
  font-size: 22px;  
  animation: fall linear forwards;  
  pointer-events: none;  
}  
  
@keyframes fall {  
  to {  
    transform: translateY(110vh) rotate(360deg);  
    opacity: 0;  
  }  
}  
  
/* Popup */  
.popup {  
  position: fixed;  
  inset: 0;  
  background: rgba(0,0,0,0.5);  
  display: none;  
  justify-content: center;  
  align-items: center;  
}  
  
.popup-content {  
  background: white;  
  padding: 25px;  
  border-radius: 20px;  
  text-align: center;  
  max-width: 300px;  
}  
  
.popup-content h2 {  
  color: #ff4d6d;  
}  
</style>  
</head>  
  
<body>  
  
<div class="container">  
  <div class="bunny">  
    🐰  
    <div class="hearts">❤️ 💕 ❤️</div>  
  </div>  
  
  <h1>Alexandra, will you be my Valentine? 💌</h1>  
  
  <div class="buttons">  
    <button id="yes">Yes 💖</button>  
    <button id="no">No 💔</button>  
  </div>  
</div>  
  
<div class="popup" id="popup">  
  <div class="popup-content">  
    <h2>Yaaay Alexandra! 💕🐰</h2>  
    <p>  
      You just made me the happiest person 💘<br><br>  
      <strong>Bélavári Alexandra ❤️ Tamás</strong>  
    </p>  
    <button onclick="closePopup()" style="margin-top:15px;background:#ff4d6d;color:white;border:none;padding:12px 20px;border-radius:30px;">  
      Forever ❤️  
    </button>  
  </div>  
</div>  
  
<audio id="music">  
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3">  
</audio>  
  
<script>  
const noBtn = document.getElementById("no");  
const yesBtn = document.getElementById("yes");  
const popup = document.getElementById("popup");  
const music = document.getElementById("music");  
  
function moveNo() {  
  const x = Math.random() * 60 + 10;  
  const y = Math.random() * 60;  
  noBtn.style.left = x + "%";  
  noBtn.style.top = y + "%";  
}  
  
noBtn.addEventListener("mouseenter", moveNo);  
noBtn.addEventListener("touchstart", moveNo);  
  
yesBtn.addEventListener("click", () => {  
  music.play();  
  popup.style.display = "flex";  
  for (let i = 0; i < 40; i++) {  
    create("🎉");  
    create("❤️");  
  }  
});  
  
function closePopup() {  
  popup.style.display = "none";  
}  
  
function create(icon) {  
  const el = document.createElement("div");  
  el.className = icon === "🎉" ? "confetti" : "heart";  
  el.textContent = icon;  
  el.style.left = Math.random() * 100 + "vw";  
  el.style.animationDuration = (Math.random() * 2 + 2) + "s";  
  document.body.appendChild(el);  
  setTimeout(() => el.remove(), 4000);  
}  
</script>  
  
</body>  
</html>  
