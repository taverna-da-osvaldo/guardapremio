<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <title>Verifica Codice Lotteria</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 50px;
      background-color: #f7f7f7;
    }
    h1 {
      color: #333;
    }
    input, button {
      font-size: 1.2em;
      padding: 10px;
      margin: 10px;
    }
    #risultato {
      margin-top: 20px;
      font-size: 1.4em;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <h1>Verifica il tuo codice lotteria</h1>
  <input type="text" id="codice" placeholder="Inserisci il tuo codice">
  <button onclick="verificaCodice()">Verifica</button>

  <div id="risultato"></div>

  <script>
    // Codici vincenti (MAIUSCOLI)
    const codiciVincenti = [
      "A01",
      "A02",
      "B01",
    ];

    function verificaCodice() {
      const input = document.getElementById("codice").value.trim().toUpperCase();
      const risultato = document.getElementById("risultato");

      if (!input) {
        risultato.textContent = "⚠️ Inserisci un codice.";
        risultato.style.color = "orange";
        return;
      }

      if (codiciVincenti.includes(input)) {
        risultato.innerHTML = "🎉 <strong>COMPLIMENTI HAI VINTO!!!</strong><br>Tieni il biglietto con il codice e presentalo alla cassa al momento del pagamento.";
        risultato.style.color = "green";
      } else {
        risultato.textContent = "❌ MI DISPIACE, QUESTA VOLTA NON HAI VINTO.";
        risultato.style.color = "red";
      }
    }
  </script>

</body>
</html>
