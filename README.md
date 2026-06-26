# Wavelin
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Wavelin — MVP Prototype</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;500;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --white:#FFFFFF;
    --ice:#F5F8FF;
    --ice-2:#EBF1FF;
    --royal:#2962FF;
    --royal-dark:#1E4FD6;
    --navy:#0A1A3C;
    --soft:#7FA8FF;
    --line:#E3EBFE;
    --grey:#6B7A99;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  body{
    font-family:'Inter',sans-serif;
    background:var(--white);
    color:var(--navy);
    height:100vh;
    overflow:hidden;
  }
  .app{
    display:grid;
    grid-template-columns:240px 1fr;
    grid-template-rows:1fr 88px;
    height:100vh;
  }

  /* ===== Sidebar ===== */
  .sidebar{
    grid-row:1/2;
    background:var(--ice);
    border-right:1px solid var(--line);
    padding:28px 20px;
    display:flex;
    flex-direction:column;
    gap:32px;
    overflow-y:auto;
  }
  .logo{
    display:flex;
    align-items:center;
    gap:10px;
    padding:0 4px;
  }
  .logo svg{width:34px;height:34px;}
  .logo span{
    font-family:'Outfit',sans-serif;
    font-weight:700;
    font-size:20px;
    letter-spacing:-0.02em;
    color:var(--navy);
  }
  .nav-group{display:flex;flex-direction:column;gap:2px;}
  .nav-label{
    font-size:11px;
    font-weight:600;
    letter-spacing:0.08em;
    color:var(--grey);
    text-transform:uppercase;
    padding:0 12px;
    margin-bottom:8px;
  }
  .nav-item{
    display:flex;
    align-items:center;
    gap:12px;
    padding:10px 12px;
    border-radius:10px;
    font-size:14px;
    font-weight:500;
    color:var(--navy);
    cursor:pointer;
    transition:background .15s, color .15s;
  }
  .nav-item svg{width:18px;height:18px;flex-shrink:0;}
  .nav-item:hover{background:var(--ice-2);}
  .nav-item.active{background:var(--royal);color:#fff;}
  .nav-item.active svg{stroke:#fff;}
  .upload-btn{
    margin-top:auto;
    background:var(--navy);
    color:#fff;
    border:none;
    border-radius:12px;
    padding:13px;
    font-family:'Inter',sans-serif;
    font-weight:600;
    font-size:13.5px;
    cursor:pointer;
    display:flex;
    align-items:center;
    justify-content:center;
    gap:8px;
    transition:background .15s;
  }
  .upload-btn:hover{background:#142552;}

  /* ===== Main ===== */
  .main{
    grid-row:1/2;
    overflow-y:auto;
    background:var(--white);
  }
  .topbar{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:24px 36px 0 36px;
  }
  .search{
    flex:1;
    max-width:420px;
    display:flex;
    align-items:center;
    gap:10px;
    background:var(--ice);
    border:1px solid var(--line);
    border-radius:999px;
    padding:10px 16px;
  }
  .search input{
    border:none;background:none;outline:none;
    font-family:'Inter';font-size:14px;width:100%;color:var(--navy);
  }
  .search svg{width:16px;height:16px;stroke:var(--grey);flex-shrink:0;}
  .profile{
    display:flex;align-items:center;gap:10px;
    background:var(--ice);
    border-radius:999px;
    padding:6px 14px 6px 6px;
    cursor:pointer;
  }
  .profile .avatar{
    width:30px;height:30px;border-radius:50%;
    background:linear-gradient(135deg,var(--royal),var(--soft));
  }
  .profile span{font-size:13.5px;font-weight:600;}

  .content{padding:32px 36px 24px 36px;}
  .greeting{
    font-family:'Outfit',sans-serif;
    font-size:28px;
    font-weight:700;
    letter-spacing:-0.02em;
    margin-bottom:6px;
  }
  .subgreeting{color:var(--grey);font-size:14px;margin-bottom:28px;}

  .section-title{
    font-family:'Outfit',sans-serif;
    font-size:17px;
    font-weight:600;
    margin:30px 0 14px 0;
    display:flex;align-items:center;justify-content:space-between;
  }
  .section-title a{font-size:12.5px;color:var(--royal);font-weight:600;text-decoration:none;}

  .grid{
    display:grid;
    grid-template-columns:repeat(auto-fill,minmax(150px,1fr));
    gap:18px;
  }
  .card{
    background:var(--ice);
    border:1px solid var(--line);
    border-radius:14px;
    padding:14px;
    cursor:pointer;
    transition:transform .15s, box-shadow .15s, border-color .15s;
    position:relative;
  }
  .card:hover{
    transform:translateY(-3px);
    border-color:var(--soft);
    box-shadow:0 10px 24px -8px rgba(41,98,255,0.25);
  }
  .art{
    width:100%;aspect-ratio:1/1;
    border-radius:10px;
    margin-bottom:12px;
    display:flex;align-items:center;justify-content:center;
    position:relative;
    overflow:hidden;
  }
  .play-fab{
    position:absolute;
    bottom:8px;right:8px;
    width:36px;height:36px;
    background:var(--royal);
    border-radius:50%;
    display:flex;align-items:center;justify-content:center;
    opacity:0;
    transform:translateY(6px);
    transition:opacity .15s, transform .15s;
    box-shadow:0 6px 16px -4px rgba(41,98,255,0.5);
  }
  .card:hover .play-fab{opacity:1;transform:translateY(0);}
  .play-fab svg{width:14px;height:14px;fill:#fff;}
  .card-title{font-size:13.5px;font-weight:600;margin-bottom:3px;line-height:1.3;}
  .card-sub{font-size:12px;color:var(--grey);}
  .badge-original{
    position:absolute;top:8px;left:8px;
    background:rgba(255,255,255,.92);
    color:var(--royal);
    font-size:9.5px;font-weight:700;
    letter-spacing:.04em;
    padding:3px 7px;
    border-radius:6px;
    text-transform:uppercase;
    z-index:2;
  }

  .lyrics-panel{
    background:var(--ice);
    border:1px solid var(--line);
    border-radius:16px;
    padding:24px;
    margin-top:30px;
  }
  .lyrics-panel h3{font-family:'Outfit';font-size:15px;margin-bottom:14px;}
  .lyric-line{
    font-size:14px;
    line-height:2.1;
    color:var(--grey);
    transition:color .15s;
  }
  .lyric-line.current{
    color:var(--royal);
    font-weight:600;
    font-size:15.5px;
  }

  /* ===== Now Playing Bar ===== */
  .now-playing{
    grid-column:1/3;
    background:var(--white);
    border-top:1px solid var(--line);
    display:grid;
    grid-template-columns:1fr 2fr 1fr;
    align-items:center;
    padding:0 24px;
    gap:16px;
  }
  .np-track{display:flex;align-items:center;gap:12px;}
  .np-art{
    width:52px;height:52px;border-radius:8px;
    background:linear-gradient(135deg,var(--royal),var(--soft));
    flex-shrink:0;
  }
  .np-meta .t{font-size:13.5px;font-weight:600;}
  .np-meta .a{font-size:12px;color:var(--grey);}
  .np-heart{
    margin-left:8px;width:18px;height:18px;stroke:var(--grey);cursor:pointer;
  }
  .np-heart.active{stroke:var(--royal);fill:var(--royal);}

  .np-center{display:flex;flex-direction:column;align-items:center;gap:8px;}
  .np-controls{display:flex;align-items:center;gap:20px;}
  .np-controls svg{width:18px;height:18px;cursor:pointer;stroke:var(--navy);}
  .np-play{
    width:36px;height:36px;border-radius:50%;
    background:var(--royal);
    display:flex;align-items:center;justify-content:center;
    cursor:pointer;
  }
  .np-play svg{width:14px;height:14px;fill:#fff;stroke:none;}
  .np-progress{
    width:100%;max-width:480px;
    display:flex;align-items:center;gap:8px;
  }
  .np-progress span{font-size:11px;color:var(--grey);width:32px;text-align:center;}
  .bar-track{
    flex:1;height:4px;background:var(--ice-2);border-radius:99px;position:relative;cursor:pointer;
  }
  .bar-fill{
    position:absolute;left:0;top:0;height:100%;width:34%;
    background:var(--royal);border-radius:99px;
  }
  .bar-fill::after{
    content:'';position:absolute;right:-5px;top:50%;transform:translateY(-50%);
    width:10px;height:10px;border-radius:50%;background:var(--royal);
    box-shadow:0 0 0 3px rgba(41,98,255,0.15);
  }

  .np-right{display:flex;align-items:center;justify-content:flex-end;gap:16px;}
  .np-right svg{width:17px;cursor:pointer;stroke:var(--grey);transition:stroke .15s;}
  .np-right svg:hover{stroke:var(--royal);}
  .np-right .pill{
    display:flex;align-items:center;gap:6px;
    background:var(--ice);
    border:1px solid var(--line);
    border-radius:999px;
    padding:6px 12px;
    font-size:11.5px;font-weight:600;color:var(--royal);
    cursor:pointer;
  }
  .np-right .pill svg{width:13px;stroke:var(--royal);}

  .badge-free{
    background:var(--ice-2);color:var(--royal);
    font-size:10px;font-weight:700;letter-spacing:.05em;
    padding:3px 9px;border-radius:999px;text-transform:uppercase;
    cursor:pointer;
  }
  .badge-premium{
    background:linear-gradient(135deg,var(--royal),var(--soft));color:#fff;
    font-size:10px;font-weight:700;letter-spacing:.05em;
    padding:3px 9px;border-radius:999px;text-transform:uppercase;
    cursor:pointer;
  }

  /* ===== Mods & Effects panel ===== */
  .mods-grid{
    display:grid;
    grid-template-columns:repeat(auto-fill,minmax(150px,1fr));
    gap:14px;
  }
  .mod-card{
    background:var(--ice);
    border:1px solid var(--line);
    border-radius:14px;
    padding:16px 14px;
    cursor:pointer;
    position:relative;
    transition:transform .15s, border-color .15s, box-shadow .15s;
  }
  .mod-card:hover{transform:translateY(-2px);border-color:var(--soft);}
  .mod-card .mod-icon{
    width:34px;height:34px;border-radius:9px;
    background:linear-gradient(135deg,var(--royal),var(--soft));
    display:flex;align-items:center;justify-content:center;
    margin-bottom:10px;
  }
  .mod-card .mod-icon svg{width:16px;height:16px;stroke:#fff;}
  .mod-card .mod-name{font-size:13.5px;font-weight:600;margin-bottom:2px;}
  .mod-card .mod-tag{font-size:11px;color:var(--grey);}
  .mod-card.locked{opacity:0.92;}
  .mod-card.locked .mod-icon{
    background:linear-gradient(135deg,#B9C6E8,#D9E3FF);
  }
  .mod-lock{
    position:absolute;top:12px;right:12px;
    width:24px;height:24px;border-radius:50%;
    background:var(--navy);
    display:flex;align-items:center;justify-content:center;
  }
  .mod-lock svg{width:12px;height:12px;stroke:#fff;}

  /* ===== Ad strip (free tier) ===== */
  .ad-strip{
    background:var(--ice-2);
    border:1px dashed var(--soft);
    border-radius:12px;
    padding:14px 18px;
    display:flex;align-items:center;justify-content:space-between;
    margin-bottom:24px;
    font-size:12.5px;
    color:var(--grey);
  }
  .ad-strip b{color:var(--navy);}
  .ad-strip .pill{
    background:var(--royal);color:#fff;
    font-size:11px;font-weight:700;
    padding:5px 12px;border-radius:999px;
  }

  /* ===== Pricing modal ===== */
  .pricing-modal{
    background:#fff;border-radius:20px;padding:34px;width:460px;
    box-shadow:0 30px 60px -15px rgba(10,26,60,0.3);
    max-height:88vh;overflow-y:auto;
  }
  .pricing-header{text-align:center;margin-bottom:24px;}
  .pricing-header .crown{
    width:48px;height:48px;border-radius:14px;
    background:linear-gradient(135deg,var(--royal),var(--soft));
    display:flex;align-items:center;justify-content:center;
    margin:0 auto 14px auto;
  }
  .pricing-header .crown svg{width:22px;height:22px;stroke:#fff;}
  .pricing-header h2{font-family:'Outfit';font-size:21px;margin-bottom:6px;}
  .pricing-header p{font-size:13px;color:var(--grey);}

  .plan-list{display:flex;flex-direction:column;gap:10px;margin-bottom:22px;}
  .plan{
    border:1.5px solid var(--line);
    border-radius:14px;
    padding:14px 16px;
    display:flex;align-items:center;justify-content:space-between;
    cursor:pointer;
    transition:border-color .15s, background .15s;
  }
  .plan:hover{border-color:var(--soft);}
  .plan.selected{border-color:var(--royal);background:var(--ice);}
  .plan .plan-info{display:flex;align-items:center;gap:12px;}
  .plan .radio{
    width:18px;height:18px;border-radius:50%;
    border:2px solid var(--line);
    flex-shrink:0;
    position:relative;
  }
  .plan.selected .radio{border-color:var(--royal);}
  .plan.selected .radio::after{
    content:'';position:absolute;inset:3px;border-radius:50%;background:var(--royal);
  }
  .plan-name{font-size:14px;font-weight:600;}
  .plan-note{font-size:11.5px;color:var(--grey);}
  .plan-price{font-size:15px;font-weight:700;color:var(--navy);text-align:right;}
  .plan-tag{
    font-size:9.5px;font-weight:700;letter-spacing:.04em;
    background:var(--royal);color:#fff;
    padding:2px 7px;border-radius:6px;
    text-transform:uppercase;
    margin-left:8px;
  }
  .plan-tag.trial{background:#16A34A;}

  .feature-check-list{
    display:flex;flex-direction:column;gap:9px;margin-bottom:24px;
  }
  .feature-check-list div{
    display:flex;align-items:center;gap:10px;font-size:13px;color:var(--navy);
  }
  .feature-check-list svg{width:15px;height:15px;stroke:var(--royal);flex-shrink:0;}

  .btn-premium{
    width:100%;background:var(--royal);color:#fff;border:none;border-radius:12px;
    padding:14px;font-weight:700;font-size:14.5px;cursor:pointer;font-family:'Inter';
    box-shadow:0 10px 24px -6px rgba(41,98,255,0.45);
  }
  .btn-premium:hover{background:var(--royal-dark);}

  /* ===== Download limit modal ===== */
  .limit-modal{
    background:#fff;border-radius:18px;padding:30px;width:380px;
    box-shadow:0 30px 60px -15px rgba(10,26,60,0.3);
    text-align:center;
  }
  .limit-modal .icon-circle{
    width:54px;height:54px;border-radius:50%;
    background:var(--ice-2);
    display:flex;align-items:center;justify-content:center;
    margin:0 auto 16px auto;
  }
  .limit-modal .icon-circle svg{width:24px;height:24px;stroke:var(--royal);}
  .limit-modal h2{font-family:'Outfit';font-size:18px;margin-bottom:6px;}
  .limit-modal p{font-size:13px;color:var(--grey);margin-bottom:22px;line-height:1.5;}
  .limit-options{display:flex;flex-direction:column;gap:10px;}
  .opt-btn{
    display:flex;align-items:center;justify-content:center;gap:8px;
    border-radius:12px;padding:13px;font-weight:600;font-size:13.5px;
    cursor:pointer;font-family:'Inter';border:none;
  }
  .opt-watch{background:var(--ice);border:1.5px solid var(--line);color:var(--navy);}
  .opt-watch:hover{border-color:var(--soft);}
  .opt-premium{background:var(--royal);color:#fff;}
  .opt-premium:hover{background:var(--royal-dark);}
  .limit-counter{
    font-size:11.5px;color:var(--grey);margin-top:16px;
  }

  /* ===== Browse categories grid ===== */
  .browse-section{padding:18px 36px 4px 36px;}
  .browse-grid{
    display:grid;
    grid-template-columns:repeat(auto-fill,minmax(140px,1fr));
    gap:14px;
  }
  .cat-tile{
    position:relative;
    aspect-ratio:1/1;
    border-radius:14px;
    overflow:hidden;
    cursor:pointer;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    padding:10px;
    transition:transform .15s, box-shadow .15s;
  }
  .cat-tile:hover{transform:translateY(-3px);box-shadow:0 14px 28px -10px rgba(10,26,60,0.28);}
  .cat-tile::before{
    content:'';position:absolute;inset:0;
    background:rgba(10,26,60,0.18);
  }
  .cat-tile span{
    position:relative;z-index:1;
    color:#fff;font-family:'Outfit',sans-serif;font-weight:700;font-size:15px;
    text-shadow:0 2px 8px rgba(0,0,0,0.35);
    line-height:1.25;
  }

  /* Modal */
  .modal-overlay{
    position:fixed;inset:0;background:rgba(10,26,60,0.45);
    display:none;align-items:center;justify-content:center;z-index:50;
  }
  .modal-overlay.show{display:flex;}
  .modal{
    background:#fff;border-radius:18px;padding:32px;width:380px;
    box-shadow:0 30px 60px -15px rgba(10,26,60,0.3);
  }
  .modal h2{font-family:'Outfit';font-size:19px;margin-bottom:6px;}
  .modal p{font-size:13px;color:var(--grey);margin-bottom:20px;}
  .drop-zone{
    border:1.5px dashed var(--soft);
    border-radius:12px;
    padding:30px;
    text-align:center;
    background:var(--ice);
    margin-bottom:16px;
  }
  .drop-zone svg{width:28px;height:28px;stroke:var(--royal);margin-bottom:8px;}
  .drop-zone p{font-size:13px;color:var(--navy);font-weight:500;margin:0;}
  .drop-zone span{font-size:11.5px;color:var(--grey);}
  .modal-actions{display:flex;gap:10px;margin-top:8px;}
  .btn-primary{
    flex:1;background:var(--royal);color:#fff;border:none;border-radius:10px;
    padding:12px;font-weight:600;font-size:13.5px;cursor:pointer;font-family:'Inter';
  }
  .btn-ghost{
    background:none;border:1px solid var(--line);color:var(--navy);
    border-radius:10px;padding:12px 18px;font-weight:600;font-size:13.5px;cursor:pointer;font-family:'Inter';
  }

  .toast{
    position:fixed;bottom:110px;right:30px;
    background:var(--navy);color:#fff;
    padding:13px 20px;border-radius:10px;
    font-size:13px;font-weight:500;
    box-shadow:0 12px 30px -8px rgba(10,26,60,0.4);
    transform:translateY(20px);opacity:0;
    transition:transform .25s, opacity .25s;
    z-index:60;
  }
  .toast.show{transform:translateY(0);opacity:1;}

  ::-webkit-scrollbar{width:8px;}
  ::-webkit-scrollbar-thumb{background:var(--line);border-radius:99px;}
</style>
</head>
<body>

<div class="app">

  <!-- SIDEBAR -->
  <div class="sidebar">
    <div class="logo">
      <svg viewBox="0 0 40 40" fill="none">
        <path d="M3 22c2-9 4-14 6-14s3 16 5 16 2-22 5-22 3 26 5 26 2-18 4-18 3 12 5 12 2-7 4-7" stroke="#2962FF" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
      <span>Wavelin</span>
    </div>

    <div class="nav-group">
      <div class="nav-item active" data-tab="home">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/></svg>
        Home
      </div>
      <div class="nav-item" data-tab="search">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3"/></svg>
        Search
      </div>
      <div class="nav-item" data-tab="library">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg>
        Your Library
      </div>
    </div>

    <div class="nav-group">
      <div class="nav-label">Your Music</div>
      <div class="nav-item" data-tab="uploads">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
        My Uploads
      </div>
      <div class="nav-item" data-tab="playlists">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="8" y1="6" x2="21" y2="6"/><line x1="8" y1="12" x2="21" y2="12"/><line x1="8" y1="18" x2="21" y2="18"/><line x1="3" y1="6" x2="3.01" y2="6"/><line x1="3" y1="12" x2="3.01" y2="12"/><line x1="3" y1="18" x2="3.01" y2="18"/></svg>
        Playlists
      </div>
      <div class="nav-item" data-tab="sleep">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
        Sleep Timer
      </div>
      <div class="nav-item" data-tab="effects">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 21v-7M4 10V3M12 21v-9M12 8V3M20 21v-5M20 12V3M1 14h6M9 8h6M17 16h6"/></svg>
        Mods & Effects
      </div>
    </div>

    <button class="upload-btn" id="openPremium" style="background:linear-gradient(135deg,var(--royal),var(--soft));margin-top:auto;">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2" stroke-linecap="round"><path d="M12 2l2.5 7H22l-6 4.5L18 21l-6-4.2L6 21l2-7.5L2 9h7.5z"/></svg>
      Go Premium
    </button>
    <button class="upload-btn" id="openUpload">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2" stroke-linecap="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
      Upload Track
    </button>
  </div>

  <!-- MAIN -->
  <div class="main">
    <div class="topbar">
      <div class="search">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3"/></svg>
        <input type="text" placeholder="Search songs, artists, your uploads...">
      </div>
      <div class="profile">
        <div class="avatar"></div>
        <span>Alex</span>
      </div>
    </div>

    <div class="browse-section">
      <div class="section-title" style="margin-top:22px;">Browse all</div>
      <div class="browse-grid">
        <div class="cat-tile" style="background:linear-gradient(135deg,#3B7A57,#1F4D38);" data-cat="Pop"><span>Pop</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#7A2E4D,#3D1626);" data-cat="Love"><span>Love</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#2962FF,#7FA8FF);" data-cat="Best of the Year"><span>Best of<br>the Year</span></div>

        <div class="cat-tile" style="background:linear-gradient(135deg,#2A2A2A,#0D0D0D);" data-cat="Rock"><span>Rock</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#5C3A2E,#2A1810);" data-cat="Party"><span>Party</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#1A2238,#0A1A3C);" data-cat="Sad"><span>Sad</span></div>

        <div class="cat-tile" style="background:linear-gradient(135deg,#1B3A5C,#0A1A3C);" data-cat="Hip-Hop"><span>Hip-Hop</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#E94B3C,#F4D03F,#2ECC71,#2962FF);" data-cat="Pride"><span>Pride</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#7FA8FF,#F5F8FF);" data-cat="Summer"><span>Summer</span></div>

        <div class="cat-tile" style="background:linear-gradient(135deg,#6C3FA0,#3B1F5C);" data-cat="R&B"><span>R&amp;B</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#4A4A4A,#1A1A1A);" data-cat="Gym"><span>Gym</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#2D1B3D,#100A18);" data-cat="Faded"><span>Faded</span></div>

        <div class="cat-tile" style="background:linear-gradient(135deg,#1E8E5A,#0D3B26);" data-cat="Afrosounds"><span>Afrosounds</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#2E4A66,#16222E);" data-cat="Chill"><span>Chill</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#1C2B1F,#0A120B);" data-cat="Inspiration"><span>Inspiration</span></div>

        <div class="cat-tile" style="background:linear-gradient(135deg,#8E1F1F,#2A0A0A);" data-cat="Angry"><span>Angry</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#5A5247,#2A2620);" data-cat="Country"><span>Country</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#2962FF,#0A1A3C);" data-cat="Caribbean"><span>Caribbean</span></div>

        <div class="cat-tile" style="background:linear-gradient(135deg,#0E9E73,#0A3D2C);" data-cat="Electronic"><span>Electronic</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#3A6EA5,#1C3A5C);" data-cat="Family & Kids"><span>Family &amp; Kids</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#5C8A7A,#2E4A3D);" data-cat="Feel Good"><span>Feel Good</span></div>

        <div class="cat-tile" style="background:linear-gradient(135deg,#1C3A2E,#08130E);" data-cat="Focus"><span>Focus</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#5C3A5C,#2A1A2A);" data-cat="Gospel"><span>Gospel</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#0E5C5C,#082E2E);" data-cat="Jazz"><span>Jazz</span></div>

        <div class="cat-tile" style="background:linear-gradient(135deg,#A0622E,#4A2C12);" data-cat="Latin"><span>Latin</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#A0822E,#4A3A12);" data-cat="Punjabi"><span>Punjabi</span></div>
        <div class="cat-tile" style="background:linear-gradient(135deg,#4A6A8A,#1E2E3E);" data-cat="Sleep"><span>Sleep</span></div>
      </div>
    </div>

    <div class="content" style="padding-top:8px;">
      <div class="greeting">Good evening, Alex</div>
      <div class="subgreeting">Free forever core experience · Upload unlimited original tracks · Premium unlocks every mod & unlimited downloads</div>

      <div class="section-title">Your uploads <a>See all</a></div>
      <div class="grid" id="uploadsGrid">
        <div class="card">
          <div class="art" style="background:linear-gradient(135deg,#2962FF,#7FA8FF);">
            <span class="badge-original">Original</span>
            <div class="play-fab"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></div>
          </div>
          <div class="card-title">Midnight Glass</div>
          <div class="card-sub">Alex · You</div>
        </div>
        <div class="card">
          <div class="art" style="background:linear-gradient(135deg,#0A1A3C,#2962FF);">
            <span class="badge-original">Original</span>
            <div class="play-fab"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></div>
          </div>
          <div class="card-title">Static Bloom</div>
          <div class="card-sub">Alex · You</div>
        </div>
        <div class="card" id="addUploadCard" style="display:flex;align-items:center;justify-content:center;flex-direction:column;border-style:dashed;border-color:var(--soft);">
          <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#2962FF" stroke-width="2" stroke-linecap="round" style="margin-bottom:8px;"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
          <div class="card-title" style="color:var(--royal);">Upload new</div>
        </div>
      </div>

      <div class="section-title">Made for you <a>See all</a></div>
      <div class="grid">
        <div class="card">
          <div class="art" style="background:linear-gradient(135deg,#7FA8FF,#EBF1FF);">
            <div class="play-fab"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></div>
          </div>
          <div class="card-title">Late Night Focus</div>
          <div class="card-sub">Playlist · Wavelin</div>
        </div>
        <div class="card">
          <div class="art" style="background:linear-gradient(135deg,#2962FF,#0A1A3C);">
            <div class="play-fab"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></div>
          </div>
          <div class="card-title">Drift & Dream</div>
          <div class="card-sub">Sleep mix</div>
        </div>
        <div class="card">
          <div class="art" style="background:linear-gradient(135deg,#EBF1FF,#7FA8FF);">
            <div class="play-fab"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></div>
          </div>
          <div class="card-title">Lo-fi Royal</div>
          <div class="card-sub">Chill beats</div>
        </div>
        <div class="card">
          <div class="art" style="background:linear-gradient(135deg,#0A1A3C,#7FA8FF);">
            <div class="play-fab"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></div>
          </div>
          <div class="card-title">Indie Rising</div>
          <div class="card-sub">New finds</div>
        </div>
        <div class="card">
          <div class="art" style="background:linear-gradient(135deg,#2962FF,#EBF1FF);">
            <div class="play-fab"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></div>
          </div>
          <div class="card-title">Bass Reverb Mod</div>
          <div class="card-sub">Effect pack</div>
        </div>
      </div>

      <div class="lyrics-panel">
        <h3>Lyrics — Midnight Glass</h3>
        <div class="lyric-line">City lights blur into rain</div>
        <div class="lyric-line current">We're a wavelength, not a name</div>
        <div class="lyric-line">Echoes folding into blue</div>
        <div class="lyric-line">Static skyline, only you</div>
      </div>

      <div class="ad-strip">
        <span>You're on the <b>Free plan</b> — a short audio ad plays between every few tracks</span>
        <span class="pill" id="adRemoveBtn" style="cursor:pointer;">Remove ads</span>
      </div>

      <div class="section-title">Mods & Effects</div>
      <div class="mods-grid">
        <div class="mod-card" data-mod="Slowed">
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg></div>
          <div class="mod-name">Slowed</div>
          <div class="mod-tag">Free</div>
        </div>
        <div class="mod-card" data-mod="Sped up">
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M13 2L3 14h9l-1 8 10-12h-9z"/></svg></div>
          <div class="mod-name">Sped up</div>
          <div class="mod-tag">Free</div>
        </div>
        <div class="mod-card" data-mod="Nightcore">
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg></div>
          <div class="mod-name">Nightcore</div>
          <div class="mod-tag">Free</div>
        </div>
        <div class="mod-card" data-mod="Daycore">
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="5"/><line x1="12" y1="1" x2="12" y2="3"/><line x1="12" y1="21" x2="12" y2="23"/><line x1="4.2" y1="4.2" x2="5.6" y2="5.6"/><line x1="18.4" y1="18.4" x2="19.8" y2="19.8"/></svg></div>
          <div class="mod-name">Daycore</div>
          <div class="mod-tag">Free</div>
        </div>
        <div class="mod-card" data-mod="Slowed + Reverb">
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M2 12h4l3-9 4 18 3-9h6"/></svg></div>
          <div class="mod-name">Slowed + Reverb</div>
          <div class="mod-tag">Free</div>
        </div>
        <div class="mod-card" data-mod="Muffled">
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M11 5L6 9H2v6h4l5 4V5z"/><line x1="23" y1="9" x2="17" y2="15"/><line x1="17" y1="9" x2="23" y2="15"/></svg></div>
          <div class="mod-name">Muffled</div>
          <div class="mod-tag">Free</div>
        </div>

        <div class="mod-card locked" data-mod="Lo-fi" data-locked="1">
          <div class="mod-lock"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.4" stroke-linecap="round"><rect x="5" y="11" width="14" height="9" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg></div>
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg></div>
          <div class="mod-name">Lo-fi</div>
          <div class="mod-tag">Premium</div>
        </div>
        <div class="mod-card locked" data-mod="Vaporwave" data-locked="1">
          <div class="mod-lock"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.4" stroke-linecap="round"><rect x="5" y="11" width="14" height="9" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg></div>
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M3 12h18M3 6h18M3 18h18"/></svg></div>
          <div class="mod-name">Vaporwave</div>
          <div class="mod-tag">Premium</div>
        </div>
        <div class="mod-card locked" data-mod="Chopped & Screwed" data-locked="1">
          <div class="mod-lock"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.4" stroke-linecap="round"><rect x="5" y="11" width="14" height="9" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg></div>
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><polyline points="16 3 21 3 21 8"/><line x1="4" y1="20" x2="21" y2="3"/><polyline points="21 16 21 21 16 21"/><line x1="15" y1="15" x2="21" y2="21"/><line x1="4" y1="4" x2="9" y2="9"/></svg></div>
          <div class="mod-name">Chopped & Screwed</div>
          <div class="mod-tag">Premium</div>
        </div>
        <div class="mod-card locked" data-mod="Burnt" data-locked="1">
          <div class="mod-lock"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.4" stroke-linecap="round"><rect x="5" y="11" width="14" height="9" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg></div>
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M8.5 14.5A2.5 2.5 0 0 0 11 12c0-1.38-.5-2-1-3-1.072-2.143-.224-4.054 2-6 .5 2.5 2 4.9 4 6.5 2 1.6 3 3.5 3 5.5a7 7 0 1 1-14 0c0-1.153.433-2.294 1-3a2.5 2.5 0 0 0 2.5 2.5z"/></svg></div>
          <div class="mod-name">Burnt</div>
          <div class="mod-tag">Premium</div>
        </div>
        <div class="mod-card locked" data-mod="VHS" data-locked="1">
          <div class="mod-lock"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.4" stroke-linecap="round"><rect x="5" y="11" width="14" height="9" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg></div>
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><rect x="2" y="6" width="20" height="12" rx="2"/><circle cx="8" cy="12" r="2"/><circle cx="16" cy="12" r="2"/></svg></div>
          <div class="mod-name">VHS</div>
          <div class="mod-tag">Premium</div>
        </div>
        <div class="mod-card locked" data-mod="Random" data-locked="1">
          <div class="mod-lock"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.4" stroke-linecap="round"><rect x="5" y="11" width="14" height="9" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg></div>
          <div class="mod-icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><rect x="3" y="3" width="18" height="18" rx="3"/><circle cx="8" cy="8" r="1.2" fill="#fff"/><circle cx="16" cy="16" r="1.2" fill="#fff"/><circle cx="12" cy="12" r="1.2" fill="#fff"/></svg></div>
          <div class="mod-name">Random</div>
          <div class="mod-tag">Premium</div>
        </div>
      </div>
    </div>
  </div>

  <!-- NOW PLAYING -->
  <div class="now-playing">
    <div class="np-track">
      <div class="np-art"></div>
      <div class="np-meta">
        <div class="t">Midnight Glass</div>
        <div class="a">Alex · Original upload</div>
      </div>
      <svg class="np-heart active" viewBox="0 0 24 24" fill="none" stroke-width="2"><path d="M20.8 4.6a5.5 5.5 0 0 0-7.8 0L12 5.6l-1-1a5.5 5.5 0 0 0-7.8 7.8l1 1L12 21l7.8-7.6 1-1a5.5 5.5 0 0 0 0-7.8z"/></svg>
    </div>

    <div class="np-center">
      <div class="np-controls">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><polyline points="17 1 21 5 17 9"/><path d="M3 11V9a4 4 0 0 1 4-4h14"/><polyline points="7 23 3 19 7 15"/><path d="M21 13v2a4 4 0 0 1-4 4H3"/></svg>
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><polygon points="19 20 9 12 19 4 19 20"/><line x1="5" y1="19" x2="5" y2="5"/></svg>
        <div class="np-play" id="playBtn"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></div>
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><polygon points="5 4 15 12 5 20 5 4"/><line x1="19" y1="5" x2="19" y2="19"/></svg>
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><polyline points="17 1 21 5 17 9"/><path d="M3 11V9a4 4 0 0 1 4-4h14"/><polyline points="7 23 3 19 7 15"/><path d="M21 13v2a4 4 0 0 1-4 4H3"/></svg>
      </div>
      <div class="np-progress">
        <span>1:24</span>
        <div class="bar-track"><div class="bar-fill"></div></div>
        <span>3:42</span>
      </div>
    </div>

    <div class="np-right">
      <div class="pill" id="sleepPill">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
        Sleep timer
      </div>
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" id="downloadIcon" style="cursor:pointer;"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M4 21v-7M4 10V3M12 21v-9M12 8V3M20 21v-5M20 12V3M1 14h6M9 8h6M17 16h6"/></svg>
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M11 5L6 9H2v6h4l5 4V5z"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14M15.54 8.46a5 5 0 0 1 0 7.07"/></svg>
      <span class="badge-free" id="planBadge">Free</span>
    </div>
  </div>

</div>

<!-- Upload modal -->
<div class="modal-overlay" id="uploadModal">
  <div class="modal">
    <h2>Upload your track</h2>
    <p>Share your original music. MP3, WAV or FLAC — free, unlimited.</p>
    <div class="drop-zone">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
      <p>Drag a file here or click to browse</p>
      <span>This is a prototype — no real upload happens</span>
    </div>
    <div class="modal-actions">
      <button class="btn-ghost" id="closeModal">Cancel</button>
      <button class="btn-primary" id="confirmUpload">Upload track</button>
    </div>
  </div>
</div>

<!-- Download limit modal -->
<div class="modal-overlay" id="limitModal">
  <div class="limit-modal">
    <div class="icon-circle">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
    </div>
    <h2>Daily download limit reached</h2>
    <p>You've downloaded 20 songs today on the Free plan. Watch a short ad to download one more, or go Premium for unlimited downloads.</p>
    <div class="limit-options">
      <button class="opt-btn opt-watch" id="watchAdBtn">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="#0A1A3C" stroke-width="2" stroke-linecap="round"><polygon points="5 3 19 12 5 21 5 3"/></svg>
        Watch ad to download more
      </button>
      <button class="opt-btn opt-premium" id="goPremiumFromLimit">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2" stroke-linecap="round"><path d="M12 2l2.5 7H22l-6 4.5L18 21l-6-4.2L6 21l2-7.5L2 9h7.5z"/></svg>
        Go Premium — unlimited downloads
      </button>
    </div>
    <div class="limit-counter">20 / 20 downloads used today · resets at midnight</div>
  </div>
</div>

<!-- Pricing / Premium modal -->
<div class="modal-overlay" id="premiumModal">
  <div class="pricing-modal">
    <div class="pricing-header">
      <div class="crown"><svg viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2" stroke-linecap="round"><path d="M12 2l2.5 7H22l-6 4.5L18 21l-6-4.2L6 21l2-7.5L2 9h7.5z"/></svg></div>
      <h2>Wavelin Premium</h2>
      <p>No ads, unlimited downloads, every mod unlocked</p>
    </div>

    <div class="feature-check-list">
      <div><svg viewBox="0 0 24 24" fill="none" stroke-width="2.4" stroke-linecap="round"><polyline points="20 6 9 17 4 12"/></svg> Zero ads between songs</div>
      <div><svg viewBox="0 0 24 24" fill="none" stroke-width="2.4" stroke-linecap="round"><polyline points="20 6 9 17 4 12"/></svg> Unlimited downloads, every day</div>
      <div><svg viewBox="0 0 24 24" fill="none" stroke-width="2.4" stroke-linecap="round"><polyline points="20 6 9 17 4 12"/></svg> All mods: Lo-fi, Vaporwave, Chopped & Screwed, Burnt, VHS, Random</div>
      <div><svg viewBox="0 0 24 24" fill="none" stroke-width="2.4" stroke-linecap="round"><polyline points="20 6 9 17 4 12"/></svg> Unlimited skips</div>
    </div>

    <div class="plan-list" id="planList">
      <div class="plan" data-plan="trial">
        <div class="plan-info"><div class="radio"></div><div><div class="plan-name">3-day free trial <span class="plan-tag trial">Try it</span></div><div class="plan-note">Then ₹50/week unless cancelled</div></div></div>
        <div class="plan-price">₹0</div>
      </div>
      <div class="plan" data-plan="week">
        <div class="plan-info"><div class="radio"></div><div><div class="plan-name">1 week</div><div class="plan-note">Billed weekly</div></div></div>
        <div class="plan-price">₹50</div>
      </div>
      <div class="plan selected" data-plan="3months">
        <div class="plan-info"><div class="radio"></div><div><div class="plan-name">3 months <span class="plan-tag">Most popular</span></div><div class="plan-note">≈ ₹133/month</div></div></div>
        <div class="plan-price">₹400</div>
      </div>
      <div class="plan" data-plan="year">
        <div class="plan-info"><div class="radio"></div><div><div class="plan-name">1 year <span class="plan-tag">Best value</span></div><div class="plan-note">≈ ₹83/month</div></div></div>
        <div class="plan-price">₹999</div>
      </div>
    </div>

    <button class="btn-premium" id="confirmPremium">Continue</button>
    <div class="modal-actions" style="margin-top:10px;">
      <button class="btn-ghost" id="closePremium" style="width:100%;">Not now</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
  const playBtn = document.getElementById('playBtn');
  let playing = true;
  playBtn.addEventListener('click', () => {
    playing = !playing;
    playBtn.innerHTML = playing
      ? '<svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>'
      : '<svg viewBox="0 0 24 24"><rect x="6" y="5" width="4" height="14"/><rect x="14" y="5" width="4" height="14"/></svg>';
  });

  const overlay = document.getElementById('uploadModal');
  document.getElementById('openUpload').onclick = () => overlay.classList.add('show');
  document.getElementById('addUploadCard').onclick = () => overlay.classList.add('show');
  document.getElementById('closeModal').onclick = () => overlay.classList.remove('show');
  overlay.addEventListener('click', e => { if(e.target === overlay) overlay.classList.remove('show'); });

  function showToast(msg){
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    setTimeout(()=> t.classList.remove('show'), 2400);
  }

  document.getElementById('confirmUpload').onclick = () => {
    overlay.classList.remove('show');
    showToast('✓ Track uploaded — this is a prototype demo');
  };

  document.getElementById('sleepPill').onclick = () => {
    showToast('Sleep timer: 30 min selected (demo)');
  };

  document.querySelectorAll('.nav-item').forEach(item=>{
    item.addEventListener('click', ()=>{
      document.querySelectorAll('.nav-item').forEach(i=>i.classList.remove('active'));
      item.classList.add('active');
      if(item.dataset.tab === 'effects'){
        document.querySelector('.mods-grid').scrollIntoView({behavior:'smooth', block:'start'});
      } else {
        showToast(item.textContent.trim() + ' — demo view');
      }
    });
  });

  document.querySelectorAll('.play-fab').forEach(fab=>{
    fab.addEventListener('click', (e)=>{
      e.stopPropagation();
      showToast('▶ Now playing (demo)');
    });
  });

  // ===== Premium / Pricing modal =====
  const premiumModal = document.getElementById('premiumModal');
  const limitModal = document.getElementById('limitModal');
  let isPremium = false;
  let downloadsToday = 20; // pre-set to show the limit state in this demo
  const DAILY_LIMIT = 20;

  function openPremium(){ premiumModal.classList.add('show'); }
  document.getElementById('openPremium').onclick = openPremium;
  document.getElementById('adRemoveBtn').onclick = openPremium;
  document.getElementById('closePremium').onclick = ()=> premiumModal.classList.remove('show');
  premiumModal.addEventListener('click', e=>{ if(e.target===premiumModal) premiumModal.classList.remove('show'); });

  document.querySelectorAll('.plan').forEach(plan=>{
    plan.addEventListener('click', ()=>{
      document.querySelectorAll('.plan').forEach(p=>p.classList.remove('selected'));
      plan.classList.add('selected');
    });
  });

  const planNames = {trial:'3-day free trial (₹0)', week:'1 week (₹50)', '3months':'3 months (₹400)', year:'1 year (₹999)'};
  document.getElementById('confirmPremium').onclick = ()=>{
    const selected = document.querySelector('.plan.selected');
    const planKey = selected ? selected.dataset.plan : '3months';
    premiumModal.classList.remove('show');
    isPremium = true;
    refreshPremiumState();
    showToast('✓ Premium activated — ' + planNames[planKey] + ' (demo, no real payment)');
  };

  function refreshPremiumState(){
    const badge = document.getElementById('planBadge');
    if(isPremium){
      badge.textContent = 'Premium';
      badge.classList.remove('badge-free');
      badge.classList.add('badge-premium');
      document.querySelectorAll('.mod-card.locked').forEach(card=>{
        card.classList.remove('locked');
        card.removeAttribute('data-locked');
        const tag = card.querySelector('.mod-tag');
        if(tag) tag.textContent = 'Premium ✓';
        const lock = card.querySelector('.mod-lock');
        if(lock) lock.remove();
      });
      document.querySelector('.ad-strip').style.display = 'none';
      document.getElementById('openPremium').innerHTML = '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2" stroke-linecap="round"><polyline points="20 6 9 17 4 12"/></svg> Premium active';
    }
  }

  // ===== Download flow =====
  function attemptDownload(){
    if(isPremium){
      showToast('⬇ Downloaded — unlimited on Premium');
      return;
    }
    if(downloadsToday >= DAILY_LIMIT){
      limitModal.classList.add('show');
    } else {
      downloadsToday++;
      showToast(`⬇ Downloaded · ${downloadsToday}/${DAILY_LIMIT} today`);
    }
  }
  document.getElementById('downloadIcon').onclick = attemptDownload;

  limitModal.addEventListener('click', e=>{ if(e.target===limitModal) limitModal.classList.remove('show'); });
  document.getElementById('watchAdBtn').onclick = ()=>{
    limitModal.classList.remove('show');
    showToast('▶ Playing 15s ad... ⬇ +1 download unlocked (demo)');
  };
  document.getElementById('goPremiumFromLimit').onclick = ()=>{
    limitModal.classList.remove('show');
    openPremium();
  };

  // ===== Browse categories =====
  document.querySelectorAll('.cat-tile').forEach(tile=>{
    tile.addEventListener('click', ()=>{
      showToast('Browsing "' + tile.dataset.cat + '" (demo)');
    });
  });
  document.querySelectorAll('.mod-card').forEach(card=>{
    card.addEventListener('click', ()=>{
      if(card.dataset.locked){
        openPremium();
        showToast('🔒 ' + card.dataset.mod + ' is a Premium mod');
      } else {
        showToast('🎛 Applying ' + card.dataset.mod + ' effect (demo)');
      }
    });
  });
</script>

</body>
</html>


