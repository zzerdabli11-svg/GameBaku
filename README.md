<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>GameBaku Sifariş Sistemi</title>
<style>
    body {
        font-family: 'Arial', sans-serif;
        background: #0c0c0c;
        color: #fff;
        padding: 20px;
        margin: 0;
    }

    .header {
        background: linear-gradient(45deg, #ffcc33, #ff9900);
        color: #000;
        padding: 12px;
        border-radius: 12px;
        font-weight: bold;
        text-align: center;
        margin-bottom: 25px;
        font-size: 16px;
    }

    .panel {
        background: #141414;
        border: 1px solid #2b2b2b;
        padding: 20px;
        border-radius: 15px;
        box-shadow: 0 0 10px rgba(255, 204, 51, 0.1);
    }

    h2 {
        color: #ffcc33;
        margin-bottom: 20px;
        text-align: center;
    }

    .label {
        color: #ffcc33;
        font-weight: bold;
        margin-top: 10px;
        display: block;
        font-size: 15px;
    }

    input, select {
        width: 100%;
        padding: 12px;
        border-radius: 10px;
        border: none;
        outline: none;
        background: #222;
        color: white;
        font-size: 16px;
        margin-bottom: 15px;
        transition: 0.3s;
    }

    input:focus, select:focus {
        background: #2a2a2a;
    }

    .btn {
        background: #25D366;
        padding: 14px;
        width: 100%;
        display: block;
        text-align: center;
        border-radius: 12px;
        font-size: 18px;
        color: white;
        text-decoration: none;
        font-weight: bold;
        cursor: pointer;
        transition: 0.3s;
    }

    .btn:hover {
        background: #1ebc5c;
    }

    .footer {
        margin-top: 25px;
        font-size: 13px;
        color: #888;
        text-align: center;
    }
</style>
<script>
function makeOrder() {
    let game = document.getElementById("game").value;
    let package = document.getElementById("package").value;
    let playerId = document.getElementById("playerId").value;

    if (!playerId) {
        alert("Oyun ID / Username daxil edin!");
        return;
    }

    let text = `🛒 Yeni sifariş:
🎮 Oyun: ${game}
📦 Paket: ${package}
🆔 ID / Username: ${playerId}
✅ Balansdan çıxılacaq.`;

    let url = "https://wa.me/994706775351?text=" + encodeURIComponent(text);
    window.open(url, "_blank");
}
</script>
</head>
<body>

<div class="header">
    🌙 Gecə 04:30’a qədər aktivik! Sürətli cavab, sürətli çatdırılma!
</div>

<h2>🎮 GameBaku Sifariş Et</h2>

<div class="panel">
    <span class="label">Oyun seç:</span>
    <select id="game">
        <option>PUBG Mobile UC</option>
        <option>Free Fire Elmas</option>
        <option>TikTok/Instagram Jeton</option>
    </select>

    <span class="label">Paket seç:</span>
    <select id="package">
        <option>60 UC - 1.5 AZN</option>
        <option>325 UC - 7 AZN</option>
        <option>100 Elmas - 2 AZN</option>
        <option>500 Elmas - 8 AZN</option>
        <option>100 Jeton - 1 AZN</option>
        <option>1000 Jeton - 8 AZN</option>
    </select>

    <span class="label">Oyun ID / Username:</span>
    <input id="playerId" type="text" placeholder="Məs: 123456789" />

    <a class="btn" onclick="makeOrder()">📲 WhatsApp ilə sifariş et</a>
</div>

<div class="footer">
    © 2025 GameBaku – Bütün hüquqlar qorunur.
</div>

</body>
</html>
