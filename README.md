[index (3).html](https://github.com/user-attachments/files/28637720/index.3.html)
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SFG — StillFellGay</title>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Instrument+Serif:ital@0;1&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --pink: #E91E8C;
      --pink-light: #FF6EC7;
      --pink-pale: #FFD6EE;
      --yellow: #FFE227;
      --purple: #7B2FBE;
      --dark: #0E0812;
      --white: #FFF9FE;
    }
    body { background: var(--dark); color: var(--white); font-family: 'DM Sans', sans-serif; min-height: 100vh; overflow-x: hidden; }
    body::before { content:''; position:fixed; inset:0; background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.05'/%3E%3C/svg%3E"); pointer-events:none; z-index:0; }
    .blob { position:fixed; border-radius:50%; filter:blur(140px); opacity:0.2; pointer-events:none; z-index:0; }
    .blob-1 { width:700px; height:700px; background:var(--pink); top:-300px; left:-200px; }
    .blob-2 { width:600px; height:600px; background:var(--purple); bottom:-200px; right:-150px; }
    .blob-3 { width:350px; height:350px; background:var(--yellow); top:45%; left:55%; }
    .page { position:relative; z-index:1; }

    /* HEADER */
    header { display:flex; align-items:center; justify-content:space-between; padding:1.5rem 3rem; border-bottom:1px solid rgba(255,255,255,0.07); }
    .logo { font-family:'Bebas Neue',sans-serif; font-size:2.2rem; letter-spacing:0.12em; background:linear-gradient(90deg,var(--pink-light),var(--yellow)); -webkit-background-clip:text; -webkit-text-fill-color:transparent; }
    .logo-sub { font-family:'Instrument Serif',serif; font-style:italic; font-size:0.75rem; display:block; letter-spacing:0.04em; color:rgba(255,255,255,0.35); margin-top:-6px; background:none; -webkit-text-fill-color:rgba(255,255,255,0.35); }
    .badge { background:var(--pink); color:#fff; font-size:0.7rem; font-weight:700; letter-spacing:0.15em; text-transform:uppercase; padding:0.35rem 0.9rem; border-radius:999px; }

    /* HERO */
    .hero { text-align:center; padding:5rem 2rem 2rem; }
    .hero h1 { font-family:'Bebas Neue',sans-serif; font-size:clamp(4rem,14vw,11rem); line-height:0.88; letter-spacing:0.04em; background:linear-gradient(135deg,#fff 0%,var(--pink-light) 50%,var(--yellow) 100%); -webkit-background-clip:text; -webkit-text-fill-color:transparent; margin-bottom:1rem; }
    .hero p { font-family:'Instrument Serif',serif; font-style:italic; font-size:1.15rem; color:rgba(255,255,255,0.45); max-width:400px; margin:0 auto 2rem; }

    /* SECTION TITLES */
    .section-title { font-family:'Bebas Neue',sans-serif; font-size:1.8rem; letter-spacing:0.15em; text-align:center; color:rgba(255,255,255,0.12); text-transform:uppercase; margin:4rem 0 2rem; }

    /* GALLERY */
    .gallery { max-width:900px; margin:0 auto 1rem; padding:0 1.5rem; }
    .gallery-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(180px,1fr)); gap:12px; }
    .gallery-item { position:relative; border-radius:14px; overflow:hidden; cursor:pointer; border:2px solid transparent; transition:border-color 0.2s,transform 0.15s; aspect-ratio:3/4; }
    .gallery-item:hover { border-color:var(--pink); transform:scale(1.02); }
    .gallery-item.selected { border-color:var(--yellow); }
    .gallery-item img { width:100%; height:100%; object-fit:cover; display:block; }
    .gallery-item .overlay { position:absolute; inset:0; background:rgba(14,8,18,0.0); transition:background 0.2s; display:flex; align-items:center; justify-content:center; }
    .gallery-item:hover .overlay { background:rgba(233,30,140,0.15); }
    .gallery-hint { text-align:center; font-size:0.82rem; color:rgba(255,255,255,0.3); letter-spacing:0.08em; margin-top:0.75rem; margin-bottom:1.5rem; }

    /* ANALYZE */
    .analyzer { max-width:540px; margin:0 auto 2rem; padding:0 1.5rem; text-align:center; }
    .selected-preview { display:none; margin-bottom:1.2rem; }
    .selected-preview img { width:180px; height:240px; object-fit:cover; border-radius:14px; border:2px solid var(--yellow); display:block; margin:0 auto; }
    .selected-label { font-size:0.75rem; letter-spacing:0.12em; text-transform:uppercase; color:rgba(255,255,255,0.3); margin-top:0.5rem; }
    .analyze-btn { display:inline-block; padding:1rem 2.5rem; background:var(--pink); color:#fff; font-family:'Bebas Neue',sans-serif; font-size:1.5rem; letter-spacing:0.12em; border:none; border-radius:14px; cursor:pointer; transition:background 0.2s,transform 0.1s; }
    .analyze-btn:hover { background:#d4177a; transform:scale(1.02); }
    .analyze-btn:active { transform:scale(0.97); }
    .analyze-btn:disabled { opacity:0.4; cursor:not-allowed; }

    /* LOADING */
    #loading { display:none; margin:1.5rem auto; max-width:400px; text-align:center; }
    .loader-track { width:100%; height:4px; background:rgba(255,255,255,0.1); border-radius:2px; overflow:hidden; margin-bottom:0.75rem; }
    .loader-bar { height:100%; background:linear-gradient(90deg,var(--pink),var(--pink-light),var(--yellow)); border-radius:2px; width:0%; transition:width 0.1s; }
    .loader-label { font-size:0.78rem; letter-spacing:0.12em; text-transform:uppercase; color:rgba(255,255,255,0.35); }

    /* RESULT */
    #result-box { display:none; margin-top:2rem; text-align:center; animation:popIn 0.5s cubic-bezier(0.34,1.56,0.64,1) both; }
    @keyframes popIn { from{opacity:0;transform:scale(0.6)} to{opacity:1;transform:scale(1)} }
    .verdict { font-family:'Bebas Neue',sans-serif; font-size:clamp(5rem,22vw,9rem); line-height:1; letter-spacing:0.06em; }
    .verdict.gay { background:linear-gradient(135deg,var(--pink-light),var(--yellow)); -webkit-background-clip:text; -webkit-text-fill-color:transparent; }
    .verdict.super-gay { background:linear-gradient(135deg,#ff00cc,#ffff00,#00ffcc); -webkit-background-clip:text; -webkit-text-fill-color:transparent; animation:superPulse 0.8s ease-in-out infinite alternate; }
    .verdict.hetero { background:linear-gradient(135deg,#888,#ccc); -webkit-background-clip:text; -webkit-text-fill-color:transparent; }
    @keyframes superPulse { from{letter-spacing:0.04em} to{letter-spacing:0.1em} }
    .confidence { font-size:0.78rem; letter-spacing:0.2em; text-transform:uppercase; color:rgba(255,255,255,0.3); margin-top:0.4rem; }
    .retry-btn { margin-top:1rem; background:none; border:1px solid rgba(255,255,255,0.15); color:rgba(255,255,255,0.45); padding:0.5rem 1.3rem; border-radius:8px; cursor:pointer; font-size:0.85rem; transition:border-color 0.2s,color 0.2s; }
    .retry-btn:hover { border-color:var(--pink-light); color:var(--pink-light); }

    /* QUIZ */
    .quiz { max-width:720px; margin:0 auto 5rem; padding:0 1.5rem; }
    .question-card { background:rgba(255,255,255,0.025); border:1px solid rgba(255,255,255,0.07); border-radius:14px; padding:1.2rem 1.5rem; margin-bottom:0.75rem; display:flex; align-items:center; justify-content:space-between; gap:1rem; transition:border-color 0.2s,background 0.2s; }
    .question-card:hover { border-color:rgba(233,30,140,0.3); background:rgba(233,30,140,0.05); }
    .q-num { font-family:'Bebas Neue',sans-serif; font-size:1.2rem; color:rgba(255,255,255,0.15); min-width:2rem; }
    .q-text { font-size:0.95rem; color:rgba(255,255,255,0.7); flex:1; line-height:1.5; }
    .answer-pill { font-weight:700; font-size:0.7rem; letter-spacing:0.12em; text-transform:uppercase; padding:0.35rem 1rem; border-radius:999px; white-space:nowrap; flex-shrink:0; }
    .pill-gay { background:var(--pink); color:#fff; }
    .pill-supergay { background:linear-gradient(90deg,#ff00cc,#ffcc00); color:#120a1c; }
    .pill-hetero { background:rgba(255,255,255,0.12); color:rgba(255,255,255,0.5); }

    /* FOOTER */
    footer { text-align:center; padding:2rem; border-top:1px solid rgba(255,255,255,0.06); font-size:0.78rem; color:rgba(255,255,255,0.2); letter-spacing:0.06em; }
    footer span { color:var(--pink); }
  </style>
</head>
<body>
  <div class="blob blob-1"></div>
  <div class="blob blob-2"></div>
  <div class="blob blob-3"></div>
  <div class="page">

    <header>
      <div class="logo">SFG<span class="logo-sub">StillFellGay™</span></div>
      <div class="badge">🔬 Science-Based™</div>
    </header>

    <section class="hero">
      <h1>MATHEO<br>EST-IL<br>GAY ?</h1>
      <p>Le détecteur le plus précis de l'univers. Alimenté par la science, la vérité, et l'amour.</p>
    </section>

    <!-- GALLERY -->
    <div class="section-title">— Choisir une photo de Matheo —</div>
    <div class="gallery">
      <div class="gallery-grid" id="gallery">
        <div class="gallery-item" data-idx="0"><img src="photo1.jpg" alt="Matheo 1"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="1"><img src="photo2.jpg" alt="Matheo 2"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="2"><img src="photo3.jpg" alt="Matheo 3"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="3"><img src="photo4.jpg" alt="Matheo 4"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="4"><img src="photo5.jpg" alt="Matheo 5"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="5"><img src="photo6.jpg" alt="Matheo 6"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="6"><img src="photo7.jpg" alt="Matheo 7"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="7"><img src="photo8.jpg" alt="Matheo 8"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="8"><img src="photo9.jpg" alt="Matheo 9"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="9"><img src="photo10.jpg" alt="Matheo 10"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="10"><img src="photo11.jpg" alt="Matheo 11"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="11"><img src="photo12.jpg" alt="Matheo 12"/><div class="overlay"></div></div>
        <div class="gallery-item" data-idx="12"><img src="photo13.jpg" alt="Matheo 13"/><div class="overlay"></div></div>
      </div>
      <div class="gallery-hint">Clique sur une photo pour la sélectionner</div>
    </div>

    <!-- ANALYZER -->
    <div class="analyzer">
      <div class="selected-preview" id="selected-preview">
        <img id="selected-img" src="" alt="Photo sélectionnée"/>
        <div class="selected-label">Photo sélectionnée ✓</div>
      </div>
      <button class="analyze-btn" id="analyze-btn" disabled>🔬 ANALYSER MATHEO</button>

      <div id="loading">
        <div style="margin-top:1.5rem;">
          <div class="loader-track"><div class="loader-bar" id="loader-bar"></div></div>
          <div class="loader-label" id="loader-label">En attente d'une photo…</div>
        </div>
      </div>

      <div id="result-box">
        <div class="verdict" id="verdict-text"></div>
        <div class="confidence" id="confidence-text"></div>
        <button class="retry-btn" id="retry-btn">Analyser une autre photo</button>
      </div>
    </div>

    <!-- QUIZ -->
    <div class="section-title">— Le Grand Quiz Matheo —</div>
    <div class="quiz" id="quiz-container"></div>

    <footer>Made with 💖 par des amis bienveillants · <span>SFG Labs™</span> · Tous les résultats sont définitifs et irrévocables.</footer>
  </div>

  <script>
    // GALLERY
    const photos = ['photo1.jpg','photo2.jpg','photo3.jpg','photo4.jpg','photo5.jpg','photo6.jpg','photo7.jpg','photo8.jpg','photo9.jpg','photo10.jpg','photo11.jpg','photo12.jpg','photo13.jpg'];
    let selectedPhoto = null;

    document.querySelectorAll('.gallery-item').forEach(item => {
      item.addEventListener('click', () => {
        document.querySelectorAll('.gallery-item').forEach(i => i.classList.remove('selected'));
        item.classList.add('selected');
        const idx = parseInt(item.dataset.idx);
        selectedPhoto = photos[idx];
        document.getElementById('selected-img').src = selectedPhoto;
        document.getElementById('selected-preview').style.display = 'block';
        document.getElementById('analyze-btn').disabled = false;
        document.getElementById('result-box').style.display = 'none';
        document.getElementById('loading').style.display = 'none';
      });
    });

    // ANALYZE
    const messages = [
      'Calibration des homo-capteurs quantiques…',
      'Consultation de la base de données galactique…',
      'Analyse des vibrations de l\'âme…',
      'Vérification auprès de l\'Oracle de Mykonos…',
      'Traitement des résultats en cours…',
      'Certification scientifique définitive…',
    ];

    // Résultats possibles : majorité Gay, parfois Super Gay, jamais vraiment Hétéro
    const outcomes = [
      {label:'GAY', cls:'gay', pill:'pill-gay', conf: () => (97 + Math.floor(Math.random()*3)) + '% · Résultat scientifiquement irréfutable'},
      {label:'GAY', cls:'gay', pill:'pill-gay', conf: () => '99.9% · Consensus mondial atteint'},
      {label:'GAY', cls:'gay', pill:'pill-gay', conf: () => (95 + Math.floor(Math.random()*5)) + '% · Les capteurs sont formels'},
      {label:'SUPER GAY', cls:'super-gay', pill:'pill-supergay', conf: () => '100% · Record historique battu'},
      {label:'GAY', cls:'gay', pill:'pill-gay', conf: () => '98% · L\'Oracle confirme'},
    ];

    document.getElementById('analyze-btn').addEventListener('click', () => {
      if (!selectedPhoto) return;
      document.getElementById('analyze-btn').style.display = 'none';
      document.getElementById('result-box').style.display = 'none';
      const loading = document.getElementById('loading');
      loading.style.display = 'block';
      const bar = document.getElementById('loader-bar');
      const lbl = document.getElementById('loader-label');
      bar.style.width = '0%';
      let step = 0;
      lbl.textContent = messages[0];

      const totalMs = 2800;
      const interval = setInterval(() => {
        step++;
        if (step < messages.length) lbl.textContent = messages[step];
      }, totalMs / messages.length);

      let pct = 0;
      const barInterval = setInterval(() => {
        pct += 2;
        bar.style.width = Math.min(pct, 100) + '%';
        if (pct >= 100) clearInterval(barInterval);
      }, totalMs / 50);

      setTimeout(() => {
        clearInterval(interval);
        loading.style.display = 'none';
        document.getElementById('analyze-btn').style.display = 'inline-block';
        const o = outcomes[Math.floor(Math.random() * outcomes.length)];
        const verd = document.getElementById('verdict-text');
        verd.textContent = o.label;
        verd.className = 'verdict ' + o.cls;
        document.getElementById('confidence-text').textContent = 'Confiance : ' + o.conf();
        document.getElementById('result-box').style.display = 'block';
      }, totalMs + 100);
    });

    document.getElementById('retry-btn').addEventListener('click', () => {
      document.getElementById('result-box').style.display = 'none';
      document.getElementById('selected-preview').style.display = 'none';
      document.getElementById('analyze-btn').disabled = true;
      document.querySelectorAll('.gallery-item').forEach(i => i.classList.remove('selected'));
      selectedPhoto = null;
    });

    // QUIZ — questions corrigées
    const questions = [
      { q: "Trouver que Paris c'est cher alors qu'aller au Portugal tous les jours impairs du mois, non ?", a: "Gay", t: "gay" },
      { q: "Ne pas vouloir aller à sa remise de diplôme ?", a: "Gay", t: "gay" },
      { q: "Préférer louper la fête de la musique avec des amis pour une dernière fois avant qu'ils ne partent aux quatre coins du globe ?", a: "Super Gay", t: "supergay" },
      { q: "Prendre comme prétexte que c'est cher alors que ses parents paient le voyage ?", a: "Gay", t: "gay" },
      { q: "Préférer faire des soirées sous C dans un pays dont il ne connaît personne et même pas la langue, plutôt qu'en France ?", a: "Gay", t: "gay" },
      { q: "Dire que le billet est cher alors que ça paye des putes ?", a: "Super Gay", t: "supergay" },
      { q: "Nous faire le coup de la période de clôture alors qu'il ne sait pas calculer un BFR ?", a: "Gay", t: "gay" },
      { q: "Dire qu'il sera fatigué alors qu'on l'a vu partir un lundi matin de La Rochelle pour travailler à La Roche-sur-Yon complètement démoli ?", a: "Super Gay", t: "supergay" },
    ];

    const quiz = document.getElementById('quiz-container');
    questions.forEach((item, i) => {
      const pillClass = item.t === 'supergay' ? 'pill-supergay' : 'pill-gay';
      const card = document.createElement('div');
      card.className = 'question-card';
      card.innerHTML = `
        <div class="q-num">${String(i+1).padStart(2,'0')}</div>
        <div class="q-text">${item.q}</div>
        <div class="answer-pill ${pillClass}">${item.a}</div>
      `;
      quiz.appendChild(card);
    });
  </script>
</body>
</html>
