<!DOCTYPE html>
<html>
<head>
<title>Eid Mubarak Aliza ❤️</title>

<style>

body{
text-align:center;
font-family:Arial;
background:linear-gradient(to right,#1d4350,#a43931);
color:white;
padding:40px;
overflow:hidden;
}

/* Glowing text */

.glow{
font-size:50px;
animation:glow 2s ease-in-out infinite alternate;
}

@keyframes glow{
from{text-shadow:0 0 10px #fff,0 0 20px gold;}
to{text-shadow:0 0 30px #fff,0 0 50px gold;}
}

/* Moon */

.moon{
font-size:50px;
animation:moonMove 6s infinite;
}

@keyframes moonMove{
0%{transform:translateX(0);}
50%{transform:translateX(20px);}
100%{transform:translateX(0);}
}

/* Stars */

.stars{
font-size:25px;
animation:blink 2s infinite;
}

@keyframes blink{
0%{opacity:1;}
50%{opacity:0.3;}
100%{opacity:1;}
}

.box{
background:rgba(255,255,255,0.1);
padding:20px;
border-radius:15px;
margin:20px auto;
width:80%;
}

p{
font-size:22px;
}

img{
width:220px;
border-radius:15px;
margin:10px;
animation:zoom 3s infinite alternate;
}

@keyframes zoom{
from{transform:scale(1);}
to{transform:scale(1.05);}
}

/* Button */

button{
padding:12px 25px;
font-size:18px;
border:none;
border-radius:10px;
background:gold;
cursor:pointer;
margin-top:20px;
}

button:hover{
transform:scale(1.1);
background:orange;
}

/* Fireworks */

.firework{
position:fixed;
font-size:25px;
animation:explode 2s infinite;
}

@keyframes explode{
0%{transform:scale(0); opacity:1;}
100%{transform:scale(2); opacity:0;}
}

/* Falling hearts */

.heart{
position:fixed;
top:-10px;
font-size:20px;
animation:fall linear infinite;
}

@keyframes fall{
0%{transform:translateY(-10px);}
100%{transform:translateY(100vh);}
}

</style>

</head>

<body>

<div class="moon">🌙</div>
<div class="stars">✨✨✨</div>

<h1 class="glow">Eid Mubarak Aliza</h1>
<h3>From Zeeshan ❤️</h3>

<div class="box">
<p>1️⃣ Eid Mubarak meri future wifey Aliza ❤️</p>
<p>💖 Tum meri zindagi ki sabse pyari khushi ho</p>
<img src="https://images.unsplash.com/photo-1529636798458-92182e662485">
</div>

<div class="box">
<p>2️⃣ Aliza tumhari Eid khushiyon se bhari ho 🌙</p>
<p>💖 Allah tumhe hamesha muskurata rakhe</p>
<img src="https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2">
</div>

<div class="box">
<p>3️⃣ Eid Mubarak to the most beautiful future wife Aliza ✨</p>
<p>💖 Tum meri duaon ka sabse khoobsurat jawab ho</p>
<img src="https://images.unsplash.com/photo-1494774157365-9e04c6720e47">
</div>

<div class="box">
<p>4️⃣ Meri pyari Aliza ko Eid ki bohat bohat mubarak ❤️</p>
<p>💖 Tumhari smile meri duniya roshan kar deti hai</p>
<img src="https://images.unsplash.com/photo-1517841905240-472988babdf9">
</div>

<div class="box">
<p>5️⃣ May Allah bless my future wife Aliza this Eid 🤲</p>
<p>💖 Main hamesha tumhare saath rehna chahta hoon</p>
<img src="https://images.unsplash.com/photo-1506863530036-1efeddceb993">
</div>

<button onclick="showLove()">Click for Secret Message 💌</button>

<p id="loveMessage" style="display:none; font-size:25px; margin-top:20px;">
❤️ Aliza, tum meri zindagi ka sabse khoobsurat hissa ho.  
Is Eid par meri dua hai ke Allah hamesha humein saath rakhe.  
Eid Mubarak meri future wife ❤️
</p>

<!-- Fireworks -->

<div class="firework" style="top:10%; left:20%;">🎆</div>
<div class="firework" style="top:40%; left:70%;">🎇</div>
<div class="firework" style="top:70%; left:40%;">🎆</div>

<!-- Falling hearts -->

<div class="heart" style="left:10%; animation-duration:6s;">❤️</div>
<div class="heart" style="left:30%; animation-duration:5s;">❤️</div>
<div class="heart" style="left:50%; animation-duration:7s;">❤️</div>
<div class="heart" style="left:70%; animation-duration:4s;">❤️</div>
<div class="heart" style="left:90%; animation-duration:6s;">❤️</div>

<!-- Music -->

<audio autoplay loop>
<source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<script>

function showLove(){
document.getElementById("loveMessage").style.display="block";
}

</script>

</body>
</html>
