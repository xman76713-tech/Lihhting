# Lihhting
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kaii Show Control</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#111;color:#fff}
.header{
background:#00b050;
padding:15px;
text-align:center;
font-size:28px;
font-weight:bold;
}
.menu{
display:flex;
background:#1b1b1b;
padding:10px;
justify-content:space-around;
}
.menu button{
background:#00b050;
color:white;
border:none;
padding:10px 20px;
border-radius:8px;
cursor:pointer;
}
.grid{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:15px;
padding:20px;
}
.card{
background:#222;
padding:15px;
border-radius:10px;
}
.fader{
width:100%;
}
.control{
display:grid;
grid-template-columns:repeat(4,1fr);
gap:10px;
margin-top:15px;
}
.control button{
padding:15px;
background:#00b050;
border:none;
border-radius:8px;
color:white;
font-size:16px;
}
.status{
color:#00ff66;
font-weight:bold;
}
</style>
</head>
<body>

<div class="header">
KAII SHOW CONTROL
</div>

<div class="menu">
<button>Lighting</button>
<button>Sound</button>
<button>Playlist</button>
<button>Monitor</button>
<button>Settings</button>
</div>

<div class="grid">

<div class="card">
<h2>Lighting</h2>
<p>Master Dimmer</p>
<input class="fader" type="range">
<p>Moving Head</p>
<input class="fader" type="range">
<p>Beam</p>
<input class="fader" type="range">
<p>PAR LED</p>
<input class="fader" type="range">
</div>

<div class="card">
<h2>Sound</h2>
<p>Master Volume</p>
<input class="fader" type="range">
<p>Subwoofer</p>
<input class="fader" type="range">
<p>Bass</p>
<input class="fader" type="range">
<p>Treble</p>
<input class="fader" type="range">
</div>

<div class="card">
<h2>Monitoring</h2>
<p>Lighting : <span class="status">ONLINE</span></p>
<p>Audio : <span class="status">ONLINE</span></p>
<p>DMX : <span class="status">CONNECTED</span></p>
<p>Power : <span class="status">220V</span></p>
</div>

</div>

<div class="control">
<button>GO</button>
<button>PAUSE</button>
<button>STOP</button>
<button>BLACKOUT</button>
</div>

</body>
</html>
