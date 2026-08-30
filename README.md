
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Oryx Plant Hire (PTY) Ltd — Plant &amp; Machinery Hire, Vaal Triangle</title>
<meta name="description" content="Plant and machinery hire in Sasolburg/Deneysville. Front-end loaders, excavators, TLBs, graders, skid steers, telehandlers, rollers and low beds, with operator, across the Vaal Triangle. Call 071 889 2527.">
<meta property="og:title" content="Oryx Plant Hire (PTY) Ltd">
<meta property="og:description" content="Plant and machinery hire in Sasolburg/Deneysville — equipment and operator supplied across the Vaal Triangle.">
<meta property="og:type" content="business.business">
<meta name="theme-color" content="#161616">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 44 44'%3E%3Cpath d='M8 6 H24 L14 18 H26 L8 38 V28 L18 16 H6 Z' fill='%23C81E2C' stroke='%23161616' stroke-width='1.4' stroke-linejoin='round'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#161616;
    --paper:#ffffff;
    --off:#f6f5f3;
    --steel:#5b5f66;
    --steel-light:#93979d;
    --red:#c81e2c;
    --red-bright:#e8283c;
    --red-dark:#8a0e1a;
    --maroon:#5c0f16;
    --line: rgba(22,22,22,0.09);
    --radius-lg: 22px;
    --radius-md: 16px;
    --radius-sm: 10px;
    --shadow-sm: 0 2px 10px rgba(22,22,22,0.06);
    --shadow-md: 0 12px 32px rgba(22,22,22,0.09);
    --shadow-lg: 0 24px 56px rgba(22,22,22,0.14);
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--paper);
    color:var(--ink);
    font-family:'Inter', sans-serif;
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }
  a{color:inherit;}
  .mono{font-family:'IBM Plex Mono', monospace;}
  .display{font-family:'Space Grotesk', sans-serif; letter-spacing:-0.01em;}

  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.001ms !important; animation-iteration-count:1 !important; transition-duration:0.001ms !important;}
  }

  /* ===== Scroll reveal ===== */
  .reveal{ opacity:0; transform:translateY(18px); transition:opacity 0.6s ease, transform 0.6s ease; }
  .reveal.in-view{ opacity:1; transform:translateY(0); }

  /* ===== Slim accent bar (replaces old hazard stripe) ===== */
  .accent-bar{
    height:4px;
    background:linear-gradient(90deg, var(--red) 0%, var(--red-bright) 45%, rgba(200,30,44,0.15) 100%);
  }

  /* ===== Soft camo divider — blurred, used sparingly ===== */
  .camo-soft{
    height:64px;
    position:relative;
    overflow:hidden;
    background:var(--off);
  }
  .camo-soft::before{
    content:"";
    position:absolute; inset:-30px;
    background-color:#767a52;
    background-image:
      radial-gradient(ellipse 70px 40px at 8% 40%, #2b2e1f 40%, transparent 60%),
      radial-gradient(ellipse 90px 50px at 32% 70%, #3f3320 40%, transparent 60%),
      radial-gradient(ellipse 60px 36px at 55% 25%, #8a7a56 40%, transparent 60%),
      radial-gradient(ellipse 95px 50px at 76% 65%, #2b2e1f 40%, transparent 60%),
      radial-gradient(ellipse 70px 40px at 96% 35%, #3f3320 40%, transparent 60%);
    background-repeat:repeat-x;
    background-size:340px 100%;
    filter:blur(22px);
    opacity:0.55;
  }

  /* ===== Top bar ===== */
  .topbar{
    display:flex; justify-content:space-between; align-items:center;
    padding:12px 6vw;
    background:var(--ink);
    color:var(--paper);
    font-family:'IBM Plex Mono', monospace;
    font-size:11.5px;
    letter-spacing:0.05em;
    flex-wrap:wrap;
    gap:8px;
  }
  .topbar span{opacity:0.75;}
  .topbar .status{
    color:#ff5468;
    font-weight:600;
    opacity:1;
  }
  .topbar .status::before{
    content:"● ";
  }

  /* ===== Header / nav ===== */
  header.main{
    display:flex; justify-content:space-between; align-items:center;
    padding:16px 6vw;
    background:rgba(255,255,255,0.78);
    backdrop-filter:blur(14px) saturate(1.4);
    -webkit-backdrop-filter:blur(14px) saturate(1.4);
    position:sticky; top:0; z-index:50;
    border-bottom:1px solid var(--line);
  }
  .logo{
    display:flex; align-items:center; gap:10px;
  }
  .logo-mark{
    width:36px; height:36px;
    display:flex; align-items:center; justify-content:center;
    flex-shrink:0;
  }
  .logo-mark svg{width:36px; height:36px;}
  .logo-text{
    line-height:0.85;
  }
  .logo-text .oryx-word{
    font-family:'Space Grotesk', sans-serif;
    font-weight:700;
    font-size:22px;
    letter-spacing:-0.01em;
    display:block;
    background-color:#6b6f47;
    background-image:
      radial-gradient(ellipse 8px 5px at 12% 30%, #232419 45%, transparent 46%),
      radial-gradient(ellipse 9px 6px at 38% 75%, #3f3320 45%, transparent 46%),
      radial-gradient(ellipse 6px 4px at 60% 20%, #8a7a56 45%, transparent 46%),
      radial-gradient(ellipse 10px 6px at 82% 65%, #232419 45%, transparent 46%),
      radial-gradient(ellipse 7px 5px at 96% 30%, #3f3320 45%, transparent 46%);
    background-repeat:repeat;
    background-size:34px 20px;
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
  }
  .logo-text .plant-hire{
    display:inline-block;
    background:var(--red);
    color:#fff;
    font-family:'IBM Plex Mono', monospace;
    font-weight:700;
    font-size:9px;
    letter-spacing:0.12em;
    text-transform:uppercase;
    padding:2px 8px;
    margin-top:3px;
    border-radius:999px;
  }
  nav.links{
    display:flex; gap:30px;
    font-size:14px;
    font-weight:500;
  }
  nav.links a{
    text-decoration:none;
    padding-bottom:4px;
    border-bottom:2px solid transparent;
    transition:border-color 0.15s ease, color 0.15s ease;
  }
  nav.links a:hover, nav.links a:focus-visible{ border-color:var(--red); outline:none; }
  .call-btn{
    background:var(--ink); color:var(--paper);
    font-weight:600; font-size:13.5px;
    padding:11px 20px;
    border-radius:999px;
    text-decoration:none;
    display:inline-flex; align-items:center; gap:8px;
    transition:background 0.18s ease, box-shadow 0.18s ease, transform 0.18s ease;
    white-space:nowrap;
    box-shadow:var(--shadow-sm);
  }
  .call-btn:hover, .call-btn:focus-visible{ background:var(--red); outline:none; box-shadow:var(--shadow-md); transform:translateY(-1px); }
  @media(max-width:820px){
    nav.links{display:none;}
  }

  /* ===== Hero ===== */
  .hero{
    padding:72px 6vw 0;
    display:grid;
    grid-template-columns:1.15fr 0.85fr;
    gap:48px;
    align-items:start;
    position:relative;
  }
  .hero::before{
    content:"";
    position:absolute;
    top:-60px; right:0;
    width:520px; height:520px;
    background:
      radial-gradient(circle at 30% 30%, rgba(200,30,44,0.16), transparent 60%),
      radial-gradient(circle at 70% 60%, rgba(107,111,71,0.18), transparent 60%),
      radial-gradient(circle at 50% 80%, rgba(63,51,32,0.14), transparent 60%);
    filter:blur(50px);
    z-index:-1;
    pointer-events:none;
  }
  @media(max-width:900px){
    .hero{grid-template-columns:1fr; padding:48px 6vw 0;}
  }
  .docket-tag{
    display:inline-flex; align-items:center; gap:10px;
    font-family:'IBM Plex Mono', monospace;
    font-size:12px; font-weight:600;
    letter-spacing:0.06em;
    color:var(--steel);
    background:var(--off);
    border-radius:999px;
    padding:7px 14px;
    margin-bottom:26px;
  }
  .docket-tag .dot{width:7px; height:7px; border-radius:50%; background:var(--red); display:inline-block;}
  h1.hero-title{
    font-family:'Space Grotesk', sans-serif;
    font-weight:700;
    font-size:clamp(2.4rem, 5.6vw, 4.4rem);
    line-height:1.02;
    letter-spacing:-0.02em;
    margin-bottom:22px;
  }
  h1.hero-title .accent{ color:var(--red); }
  .hero-sub{
    font-size:17px;
    line-height:1.6;
    color:var(--steel);
    max-width:46ch;
    margin-bottom:14px;
  }
  .tagline{
    font-family:'Space Grotesk', sans-serif;
    font-style:italic;
    font-weight:600;
    font-size:15px;
    color:var(--red);
    margin-bottom:28px;
  }
  .hero-ctas{
    display:flex; gap:14px; flex-wrap:wrap;
    margin-bottom:36px;
  }
  .btn-primary{
    background:var(--red);
    color:#ffffff;
    font-weight:600;
    text-decoration:none;
    padding:15px 28px;
    font-size:15px;
    border-radius:999px;
    box-shadow:var(--shadow-md);
    transition:transform 0.16s ease, box-shadow 0.16s ease, background 0.16s ease;
    display:inline-block;
  }
  .btn-primary:hover, .btn-primary:focus-visible{
    transform:translateY(-2px);
    box-shadow:var(--shadow-lg);
    background:var(--red-bright);
    outline:none;
  }
  .btn-secondary{
    background:var(--paper);
    color:var(--ink);
    font-weight:600;
    text-decoration:none;
    padding:15px 28px;
    font-size:15px;
    border-radius:999px;
    border:1.5px solid var(--line);
    transition:background 0.16s ease, border-color 0.16s ease, transform 0.16s ease;
    display:inline-flex; align-items:center; gap:8px;
  }
  .btn-secondary:hover, .btn-secondary:focus-visible{ background:var(--off); border-color:var(--ink); outline:none; transform:translateY(-2px); }

  .hero-meta{
    display:flex; gap:28px;
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    color:var(--steel);
    flex-wrap:wrap;
  }
  .hero-meta strong{ color:var(--ink); display:block; font-size:15px; margin-bottom:2px; font-family:'Inter',sans-serif; font-weight:700;}

  /* ===== Docket card (right side of hero) ===== */
  .docket-card{
    background:var(--ink);
    color:var(--paper);
    padding:30px 28px;
    position:relative;
    border-radius:var(--radius-lg);
    box-shadow:var(--shadow-lg);
    overflow:hidden;
  }
  .docket-card::before{
    content:"";
    position:absolute; top:0; left:0; right:0; height:44px;
    background-color:#6b6f47;
    background-image:
      radial-gradient(ellipse 30px 18px at 10% 30%, #2b2e1f 45%, transparent 60%),
      radial-gradient(ellipse 34px 20px at 40% 70%, #3f3320 45%, transparent 60%),
      radial-gradient(ellipse 26px 16px at 65% 25%, #8a7a56 45%, transparent 60%),
      radial-gradient(ellipse 36px 20px at 88% 60%, #2b2e1f 45%, transparent 60%);
    background-repeat: repeat-x;
    background-size: 160px 100%;
    filter:blur(10px);
    opacity:0.85;
  }
  .docket-row{
    display:flex; justify-content:space-between;
    padding:13px 0;
    border-bottom:1px solid rgba(247,244,234,0.12);
    font-family:'IBM Plex Mono', monospace;
    font-size:13px;
    gap:12px;
    position:relative;
  }
  .docket-row:last-child{border-bottom:none;}
  .docket-row .k{ color:rgba(247,244,234,0.5); }
  .docket-row .v{ text-align:right; font-weight:600; }
  .docket-head{
    font-family:'Space Grotesk', sans-serif;
    font-weight:700;
    font-size:13px;
    letter-spacing:0.06em;
    text-transform:uppercase;
    color:var(--red-bright);
    margin-bottom:14px;
    padding-top:26px;
    position:relative;
  }
  .rating-line{
    display:flex; align-items:center; gap:8px;
    margin-top:18px;
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    color:rgba(247,244,234,0.7);
  }
  .stars{ color:var(--red-bright); letter-spacing:2px; }

  /* ===== Marquee ticker (pill chips) ===== */
  .ticker-wrap{
    overflow:hidden;
    margin-top:72px;
    padding:22px 0;
  }
  .ticker{
    display:flex;
    gap:12px;
    width:max-content;
    animation:scroll 32s linear infinite;
  }
  @keyframes scroll{
    from{transform:translateX(0);}
    to{transform:translateX(-50%);}
  }
  .ticker span{
    font-family:'IBM Plex Mono', monospace;
    font-size:12.5px;
    font-weight:600;
    letter-spacing:0.03em;
    padding:9px 18px;
    white-space:nowrap;
    display:flex; align-items:center; gap:8px;
    background:var(--off);
    border-radius:999px;
    color:var(--steel);
  }
  .ticker span::before{ content:"●"; color:var(--red); font-size:8px; }

  /* ===== Section shell ===== */
  section{
    padding:88px 6vw;
  }
  .section-head{
    display:flex; justify-content:space-between; align-items:flex-end;
    margin-bottom:48px;
    gap:20px;
    flex-wrap:wrap;
  }
  .eyebrow{
    font-family:'IBM Plex Mono', monospace;
    font-size:12px; font-weight:600;
    letter-spacing:0.1em;
    color:var(--red);
    margin-bottom:10px;
    display:block;
  }
  h2.section-title{
    font-family:'Space Grotesk', sans-serif;
    font-weight:700;
    letter-spacing:-0.02em;
    font-size:clamp(1.9rem, 4vw, 2.8rem);
    line-height:1.06;
  }
  .section-note{
    max-width:32ch;
    font-size:14px;
    color:var(--steel);
    text-align:right;
  }
  @media(max-width:700px){ .section-note{ text-align:left; } }

  /* ===== Fleet — rounded cards ===== */
  .services-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(250px, 1fr));
    gap:18px;
  }
  .service-card{
    background:var(--paper);
    padding:30px 26px;
    position:relative;
    border-radius:var(--radius-md);
    border:1px solid var(--line);
    box-shadow:var(--shadow-sm);
    transition:transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
  }
  .service-card:hover{
    transform:translateY(-4px);
    box-shadow:var(--shadow-md);
    border-color:transparent;
  }
  .service-num{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    font-weight:600;
    color:var(--red);
    background:var(--off);
    border-radius:999px;
    padding:5px 12px;
    margin-bottom:18px;
    display:inline-block;
  }
  .service-card h3{
    font-family:'Space Grotesk', sans-serif;
    font-weight:700;
    letter-spacing:-0.01em;
    font-size:20px;
    margin-bottom:10px;
    line-height:1.1;
  }
  .service-card p{
    font-size:14.5px;
    color:var(--steel);
    line-height:1.6;
  }

  /* ===== How hire works ===== */
  .how-wrap{
    background:var(--ink);
    color:var(--paper);
    border-radius:32px;
    margin:0 4vw;
    width:auto;
  }
  .how-grid{
    display:grid;
    grid-template-columns:repeat(3, 1fr);
    gap:18px;
    padding:0 6vw 64px;
  }
  @media(max-width:800px){ .how-grid{grid-template-columns:1fr;} }
  .how-step{
    padding:28px 26px;
    background:rgba(255,255,255,0.05);
    border-radius:var(--radius-md);
    border:1px solid rgba(255,255,255,0.08);
  }
  .how-step .stamp{
    display:inline-block;
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    font-weight:700;
    letter-spacing:0.06em;
    color:#ffffff;
    background:var(--red);
    padding:5px 12px;
    border-radius:999px;
    margin-bottom:16px;
  }
  .how-step h4{
    font-family:'Space Grotesk', sans-serif;
    font-weight:700;
    letter-spacing:-0.01em;
    font-size:18px;
    margin-bottom:10px;
  }
  .how-step p{
    font-size:14px;
    line-height:1.6;
    color:rgba(247,244,234,0.68);
  }

  /* ===== Service area ===== */
  .area-wrap{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:56px;
    align-items:center;
  }
  @media(max-width:850px){ .area-wrap{grid-template-columns:1fr;} }
  .area-list{ list-style:none; }
  .area-list li{
    font-family:'IBM Plex Mono', monospace;
    font-size:14px;
    padding:15px 18px;
    margin-bottom:8px;
    border-radius:var(--radius-sm);
    background:var(--off);
    display:flex; justify-content:space-between;
  }
  .area-list li .d{
    color:var(--steel-light);
    background:var(--paper);
    border-radius:999px;
    padding:2px 10px;
    font-size:11px;
  }
  .area-copy p{
    font-size:15px;
    line-height:1.7;
    color:var(--steel);
    max-width:48ch;
  }
  .area-copy p + p{ margin-top:14px; }

  /* ===== Contact ===== */
  .contact-wrap{
    background:var(--off);
  }
  .contact-grid{
    display:grid;
    grid-template-columns:1.1fr 0.9fr;
    gap:24px;
  }
  @media(max-width:850px){ .contact-grid{grid-template-columns:1fr;} }
  .contact-card{
    background:var(--paper);
    border-radius:var(--radius-lg);
    box-shadow:var(--shadow-sm);
    padding:36px;
  }
  .contact-card h3{
    font-family:'Space Grotesk', sans-serif;
    font-weight:700;
    letter-spacing:-0.01em;
    font-size:22px;
    margin-bottom:22px;
  }
  .contact-line{
    display:flex; gap:14px;
    padding:16px 0;
    border-bottom:1px solid var(--line);
    align-items:flex-start;
  }
  .contact-line:last-child{ border-bottom:none; }
  .contact-line .ico{
    width:36px; height:36px;
    background:var(--ink);
    color:var(--red-bright);
    border-radius:var(--radius-sm);
    display:flex; align-items:center; justify-content:center;
    flex-shrink:0;
    font-size:16px;
  }
  .contact-line a{ text-decoration:none; font-weight:600; transition:color 0.15s ease; }
  .contact-line a:hover{ color:var(--red); }
  .contact-line .label{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    color:var(--steel-light);
    letter-spacing:0.06em;
    margin-bottom:3px;
  }
  .social-row{ display:flex; gap:10px; }
  .social-row a{
    font-size:13px;
    background:var(--off);
    padding:6px 12px;
    border-radius:999px;
    font-weight:600;
  }
  .social-row a:hover{ background:var(--red); color:#fff; }
  .cta-block{
    background:linear-gradient(155deg, var(--maroon), var(--red-dark));
    color:var(--paper);
    padding:36px;
    border-radius:var(--radius-lg);
    display:flex; flex-direction:column; justify-content:center;
    box-shadow:var(--shadow-md);
  }
  .cta-block h3{
    font-family:'Space Grotesk', sans-serif;
    font-weight:700;
    letter-spacing:-0.01em;
    font-size:26px;
    line-height:1.1;
    margin-bottom:14px;
  }
  .cta-block p{
    font-size:14.5px;
    line-height:1.6;
    opacity:0.92;
    margin-bottom:24px;
  }
  .cta-block .btn-primary{
    background:var(--paper);
    color:var(--ink);
    box-shadow:0 8px 24px rgba(0,0,0,0.25);
  }
  .cta-block .btn-primary:hover{ background:#fff; color:var(--red); }

  footer{
    padding:26px 6vw;
    display:flex; justify-content:space-between;
    font-family:'IBM Plex Mono', monospace;
    font-size:11.5px;
    color:var(--steel-light);
    flex-wrap:wrap;
    gap:8px;
    border-top:1px solid var(--line);
  }
</style>
</head>
<body>

  <div class="topbar">
    <span>PLOT 109, VAAL POWER SMALL HOLDINGS · SASOLBURG / DENEYSVILLE · 1932</span>
    <span class="status" id="statusBadge">OPEN MON–FRI, 7:30AM–5:00PM</span>
  </div>

  <header class="main">
    <div class="logo">
      <div class="logo-mark">
        <svg viewBox="0 0 44 44" xmlns="http://www.w3.org/2000/svg">
          <path d="M8 6 H24 L14 18 H26 L8 38 V28 L18 16 H6 Z" fill="#C81E2C" stroke="#17160f" stroke-width="1.4" stroke-linejoin="round"/>
          <path d="M26 24 H38 L32 18 M38 24 L32 30" fill="none" stroke="#C81E2C" stroke-width="4" stroke-linejoin="round" stroke-linecap="round"/>
        </svg>
      </div>
      <div class="logo-text">
        <span class="oryx-word">Oryx</span>
        <span class="plant-hire">Plant Hire</span>
      </div>
    </div>
    <nav class="links">
      <a href="#fleet">Fleet</a>
      <a href="#how">How it works</a>
      <a href="#area">Service area</a>
      <a href="#contact">Contact</a>
    </nav>
    <a class="call-btn" href="tel:0718892527"><span aria-hidden="true">☎</span> 071 889 2527</a>
  </header>

  <div class="accent-bar"></div>

  <section class="hero" style="padding-bottom:0;">
    <div>
      <div class="docket-tag"><span class="dot"></span> PLANT &amp; MACHINERY HIRE — VAAL TRIANGLE</div>
      <h1 class="hero-title">Equipment<br>&amp; <span class="accent">operator</span><br>on your site.</h1>
      <p class="hero-sub">Oryx Plant Hire supplies earthmoving machinery with a qualified operator for excavation, site establishment, and civil works — run under your supervision, billed portal to portal.</p>
      <p class="tagline">— We are different.</p>
      <div class="hero-ctas">
        <a class="btn-primary" href="tel:0718892527">Call for a quote →</a>
        <a class="btn-secondary" href="https://wa.me/27718892527" target="_blank" rel="noopener">WhatsApp us</a>
      </div>
      <div class="hero-meta">
        <div><strong>4.3 ★</strong> Google rating</div>
        <div><strong>Sasolburg</strong> based &amp; operating</div>
        <div><strong>2011</strong> established</div>
      </div>
    </div>

    <div class="docket-card">
      <div class="docket-head">HIRE DOCKET — SITE DETAILS</div>
      <div class="docket-row"><span class="k">Company</span><span class="v">Oryx Plant Hire (Pty) Ltd</span></div>
      <div class="docket-row"><span class="k">Site</span><span class="v">Plot 109, Vaal Power</span></div>
      <div class="docket-row"><span class="k">Nearest town</span><span class="v">Sasolburg / Deneysville</span></div>
      <div class="docket-row"><span class="k">Postal code</span><span class="v">1932</span></div>
      <div class="docket-row"><span class="k">Billing</span><span class="v">Yard-to-yard, portal to portal</span></div>
      <div class="docket-row"><span class="k">Contact</span><span class="v">071 889 2527</span></div>
      <div class="rating-line"><span class="stars">★★★★☆</span> 4.3 out of 5 — Google reviews</div>
    </div>
  </section>

  <div class="ticker-wrap">
    <div class="ticker">
      <span>FRONT-END LOADERS</span><span>EXCAVATORS</span><span>TLBS</span><span>GRADERS</span><span>SKID STEERS</span><span>TELEHANDLERS</span><span>ROLLERS</span><span>LOW BEDS</span>
      <span>FRONT-END LOADERS</span><span>EXCAVATORS</span><span>TLBS</span><span>GRADERS</span><span>SKID STEERS</span><span>TELEHANDLERS</span><span>ROLLERS</span><span>LOW BEDS</span>
    </div>
  </div>

  <section id="fleet" class="reveal">
    <div class="section-head">
      <div>
        <span class="eyebrow">The fleet</span>
        <h2 class="section-title">Eight machines.<br>One yard.</h2>
      </div>
      <p class="section-note">Every machine goes out with an operator and comes back to Plot 109 when the job's done.</p>
    </div>
    <div class="services-grid">
      <div class="service-card">
        <span class="service-num">01 / LOADERS</span>
        <h3>Front-end loaders</h3>
        <p>For loading, stockpiling and moving material around a site quickly.</p>
      </div>
      <div class="service-card">
        <span class="service-num">02 / EXCAVATORS</span>
        <h3>Excavators</h3>
        <p>Digging, trenching and bulk earthworks on farms and construction sites.</p>
      </div>
      <div class="service-card">
        <span class="service-num">03 / TLB</span>
        <h3>TLBs</h3>
        <p>Tractor-loader-backhoes for the smaller, tighter jobs a big machine can't reach.</p>
      </div>
      <div class="service-card">
        <span class="service-num">04 / GRADERS</span>
        <h3>Graders</h3>
        <p>Levelling roads, yards and pads to a proper working grade.</p>
      </div>
      <div class="service-card">
        <span class="service-num">05 / SKID STEERS</span>
        <h3>Skid steers</h3>
        <p>Compact and manoeuvrable for confined sites and finishing work.</p>
      </div>
      <div class="service-card">
        <span class="service-num">06 / TELEHANDLERS</span>
        <h3>Telehandlers</h3>
        <p>Lifting and placing material at height or over distance on site.</p>
      </div>
      <div class="service-card">
        <span class="service-num">07 / ROLLERS</span>
        <h3>Rollers</h3>
        <p>Compaction for roads, pads and surfaces before they're built on.</p>
      </div>
      <div class="service-card">
        <span class="service-num">08 / LOW BEDS</span>
        <h3>Low beds</h3>
        <p>Transport for getting heavy plant on and off site safely.</p>
      </div>
    </div>
  </section>

  <div class="how-wrap reveal" id="how">
    <section style="padding-top:64px; padding-bottom:64px;">
      <div class="section-head" style="margin-bottom:36px;">
        <div>
          <span class="eyebrow" style="color:var(--red);">How hire works</span>
          <h2 class="section-title">From the yard to your site, and back.</h2>
        </div>
      </div>
    </section>
    <div class="how-grid">
      <div class="how-step">
        <span class="stamp">STEP 01</span>
        <h4>Call it in</h4>
        <p>Tell us the job — excavation, site prep, or civil work — and we match the machine and operator to it.</p>
      </div>
      <div class="how-step">
        <span class="stamp">STEP 02</span>
        <h4>Equipment leaves the yard</h4>
        <p>The clock starts when the equipment and operator leave our premises at Plot 109, Vaal Power.</p>
      </div>
      <div class="how-step">
        <span class="stamp">STEP 03</span>
        <h4>Work runs under your watch</h4>
        <p>The operator works your site under your supervision until the job's done and the equipment returns to the yard.</p>
      </div>
    </div>
  </div>

  <section id="area" class="reveal">
    <div class="area-wrap">
      <div class="area-copy">
        <span class="eyebrow">Where we work</span>
        <h2 class="section-title" style="margin-bottom:20px;">Operating out of Sasolburg, across the Vaal.</h2>
        <p>Oryx is based at Plot 109, Vaal Power Small Holdings, between Sasolburg and Deneysville — close enough to the R716 to move equipment quickly across the wider Vaal Triangle.</p>
        <p>If your site sits outside the list, call and ask — plant moves further than the map below suggests.</p>
      </div>
      <ul class="area-list">
        <li><span>Sasolburg</span><span class="d">home base</span></li>
        <li><span>Deneysville</span><span class="d">home base</span></li>
        <li><span>Vereeniging</span><span class="d">Vaal Triangle</span></li>
        <li><span>Vanderbijlpark</span><span class="d">Vaal Triangle</span></li>
        <li><span>Meyerton</span><span class="d">Vaal Triangle</span></li>
      </ul>
    </div>
  </section>

  <div class="camo-soft"></div>

  <div class="contact-wrap reveal" id="contact">
    <section>
      <div class="section-head">
        <div>
          <span class="eyebrow">Get in touch</span>
          <h2 class="section-title">Ready when the site is.</h2>
        </div>
      </div>
      <div class="contact-grid">
        <div class="contact-card">
          <h3>Contact details</h3>
          <div class="contact-line">
            <div class="ico" aria-hidden="true">☎</div>
            <div>
              <div class="label">CALL OR WHATSAPP</div>
              <a href="tel:0718892527">071 889 2527</a>
            </div>
          </div>
          <div class="contact-line">
            <div class="ico" aria-hidden="true">✉</div>
            <div>
              <div class="label">EMAIL</div>
              <a href="mailto:planthire@mvtrans.co.za">planthire@mvtrans.co.za</a>
            </div>
          </div>
          <div class="contact-line">
            <div class="ico" aria-hidden="true">⚑</div>
            <div>
              <div class="label">SITE ADDRESS</div>
              <a href="https://maps.google.com/?q=Plot+109+Vaal+Power+Small+Holdings+Sasolburg+1932" target="_blank" rel="noopener">Plot 109, Vaal Power Small Holdings, Sasolburg, 1932</a>
            </div>
          </div>
          <div class="contact-line">
            <div class="ico" aria-hidden="true">⏱</div>
            <div>
              <div class="label">HOURS</div>
              <span id="hoursLine">Mon–Fri, 7:30am–5:00pm</span>
            </div>
          </div>
          <div class="contact-line">
            <div class="ico" aria-hidden="true">✎</div>
            <div>
              <div class="label">POSTAL ADDRESS</div>
              <span>PO Box 2866, Vereeniging, 1930</span>
            </div>
          </div>
          <div class="contact-line">
            <div class="ico" aria-hidden="true">@</div>
            <div>
              <div class="label">FOLLOW</div>
              <span class="social-row">
                <a href="https://www.facebook.com/p/Oryx-Plant-Hire-Pty-Ltd-100068432242996/" target="_blank" rel="noopener">Facebook</a>
                <a href="https://www.instagram.com/oryx_plant_hire/" target="_blank" rel="noopener">Instagram</a>
                <a href="https://www.linkedin.com/company/oryx-plant-hire/" target="_blank" rel="noopener">LinkedIn</a>
              </span>
            </div>
          </div>
        </div>
        <div class="cta-block">
          <h3>Get a quote on your job today.</h3>
          <p>Fastest way to get equipment moving is a call — tell us the job, the site, and roughly when you need it.</p>
          <a class="btn-primary" href="tel:0718892527">Call 071 889 2527 →</a>
        </div>
      </div>
    </section>
  </div>

  <footer>
    <span>© 2026 ORYX PLANT HIRE (PTY) LTD · WE ARE DIFFERENT</span>
    <span>PLOT 109, VAAL POWER, SASOLBURG, FREE STATE, 1932</span>
  </footer>
  <script>
    const revealEls = document.querySelectorAll('.reveal');
    const io = new IntersectionObserver((entries) => {
      entries.forEach(e => { if(e.isIntersecting){ e.target.classList.add('in-view'); io.unobserve(e.target); } });
    }, { threshold: 0.12 });
    revealEls.forEach(el => io.observe(el));

    // Live open/closed status — Mon–Fri, 7:30am–5:00pm, Africa/Johannesburg time
    (function(){
      const tz = 'Africa/Johannesburg';
      const now = new Date();
      const weekday = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'short' }).format(now);
      const hour = parseInt(new Intl.DateTimeFormat('en-US', { timeZone: tz, hour: '2-digit', hour12: false }).format(now), 10);
      const minute = parseInt(new Intl.DateTimeFormat('en-US', { timeZone: tz, minute: '2-digit' }).format(now), 10);
      const isWeekday = ['Mon','Tue','Wed','Thu','Fri'].includes(weekday);
      const minutesNow = hour * 60 + minute;
      const isOpen = isWeekday && minutesNow >= (7 * 60 + 30) && minutesNow < (17 * 60);

      const badge = document.getElementById('statusBadge');
      const hoursLine = document.getElementById('hoursLine');
      if(badge){
        badge.textContent = isOpen ? 'OPEN NOW · CLOSES 5:00PM' : 'CLOSED NOW · OPENS 7:30AM MON–FRI';
      }
      if(hoursLine){
        hoursLine.textContent = (isOpen ? 'Open now · ' : 'Closed now · ') + 'Mon–Fri, 7:30am–5:00pm';
      }
    })();
  </script>
</body>
</html
