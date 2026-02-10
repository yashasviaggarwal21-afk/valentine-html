<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For SleepyBear 🤍</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background-color: #FFF6E5; /* cream */
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Poppins', sans-serif;
      color: #C8A97E; /* beige */
      text-align: center;
    }

    .page {
      display: none;
      max-width: 90%;
    }

    .page.active {
      display: block;
    }

    h1 {
      font-size: 2.2rem;
      margin-bottom: 10px;
    }

    p {
      font-size: 1.2rem;
      margin-bottom: 25px;
    }

    button {
      padding: 12px 28px;
      border: none;
      border-radius: 25px;
      background-color: #E6D3B1;
      color: #8B6F47;
      font-size: 1rem;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background-color: #DCC4A3;
    }
  </style>
</head>
<body>

  <!-- Page 1 -->
  <div class="page active" id="page1">
    <h1>Hi SleepyBear 🧸</h1>
    <p>There is a surprise for you 🤍</p>
    <button onclick="nextPage(2)">Tap to see</button>
  </div>

  <!-- Page 2 -->
  <div class="page" id="page2">
    <h1>Will you be my Valentine? 💌</h1>
    <button onclick="nextPage(3)">Yes 💖</button>
  </div>

  <!-- Page 3 -->
  <div class="page" id="page3">
    <h1>Thank you for saying yes 🤍</h1>
    <p id="cuteText"></p>
  </div>

  <script>
    function nextPage(pageNumber) {
      document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
      documen
