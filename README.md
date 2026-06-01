<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Whiteout Survival — Scoreboard</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --ice: #a8d8f0;
    --ice-dark: #4a9ec4;
    --deep: #0b1e2e;
    --deep2: #112233;
    --deep3: #0d2840;
    --steel2: #2a4f6e;
    --text: #e8f4fc;
    --text-muted: #7aabcc;
    --text-dim: #4a7a99;
    --gold: #f0b429;
    --border: rgba(168,216,240,0.15);
    --border-strong: rgba(168,216,240,0.3);
    --danger: #e05a5a;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Inter', sans-serif; background: var(--deep); color: var(--text); min-height: 100vh; overflow-x: hidden; }
  body::before {
    content: ''; position: fixed; inset: 0; pointer-events: none; z-index: 0;
    background: radial-gradient(ellipse 80% 50% at 50% -10%, rgba(74,158,196,0.12) 0%, transparent 70%),
                radial-gradient(ellipse 40% 30% at 80% 80%, rgba(74,158,196,0.06) 0%, transparent 60%);
  }
  #snow { position: fixed; inset: 0; pointer-events: none; z-index: 0; opacity: 0.35; }
  .container { position: relative; z-index: 1; max-width: 1100px; margin: 0 auto; padding: 0 24px 60px; }

  /* Header */
  header { text-align: center; padding: 48px 0 20px; border-bottom: 1px solid var(--border); margin-bottom: 28px; }
  .logo-sub { font-family: 'Cinzel', serif; font-size: 11px; letter-spacing: 6px; color: var(--ice-dark); text-transform: uppercase; margin-bottom: 10px; }
  .header-title { font-family: 'Cinzel', serif; font-size: clamp(22px, 3.5vw, 34px); font-weight: 400; color: var(--text-muted); letter-spacing: 3px; }
  .header-title span { color: var(--ice); }

  /* ===== GAME NAME HERO ===== */
  .game-hero {
    text-align: center;
    padding: 32px 20px 28px;
    margin-bottom: 28px;
    cursor: pointer;
    position: relative;
  }
  .game-hero-label {
    font-size: 10px; letter-spacing: 4px; text-transform: uppercase;
    color: var(--text-dim); margin-bottom: 14px;
  }
  .game-hero-name {
    font-family: 'Cinzel', serif;
    font-size: clamp(36px, 7vw, 80px);
    font-weight: 700;
    color: var(--ice);
    letter-spacing: 4px;
    line-height: 1.1;
    text-shadow: 0 0 60px rgba(168,216,240,0.35), 0 0 120px rgba(74,158,196,0.15);
    transition: text-shadow .3s;
    min-height: 80px;
    display: flex; align-items: center; justify-content: center;
  }
  .game-hero-name.empty {
    color: var(--text-dim);
    font-family: 'Inter', sans-serif;
    font-size: clamp(14px, 2vw, 18px);
    font-weight: 400;
    font-style: italic;
    letter-spacing: 0;
    text-shadow: none;
  }
  .game-hero:hover .game-hero-name:not(.empty) {
    text-shadow: 0 0 80px rgba(168,216,240,0.55), 0 0 160px rgba(74,158,196,0.25);
  }
  .game-hero-underline {
    width: 120px; height: 2px; margin: 16px auto 0;
    background: linear-gradient(90deg, transparent, var(--ice-dark), transparent);
    opacity: 0.6;
  }
  .game-hero-hint { font-size: 11px; color: var(--text-dim); margin-top: 10px; }
  .game-hero-input-wrap {
    display: none;
    flex-direction: column;
    align-items: center;
    gap: 10px;
  }
  .game-hero-input {
    background: transparent;
    border: none;
    border-bottom: 2px solid var(--ice-dark);
    color: var(--ice);
    font-family: 'Cinzel', serif;
    font-size: clamp(30px, 6vw, 70px);
    font-weight: 700;
    text-align: center;
    letter-spacing: 4px;
    outline: none;
    padding: 4px 0 10px;
    width: 100%;
    max-width: 700px;
  }
  .game-hero-input::placeholder { color: var(--text-dim); font-family: 'Inter', sans-serif; font-size: 16px; letter-spacing: 0; font-weight: 400; }

  /* Alliance summary */
  .alliance-summary { display: flex; gap: 14px; flex-wrap: wrap; margin-bottom: 28px; }
  .alliance-card {
    flex: 1; min-width: 120px;
    background: var(--deep2); border: 1px solid var(--border); border-radius: 12px;
    padding: 14px 18px; text-align: center; transition: border-color .2s, transform .2s;
  }
  .alliance-card:hover { border-color: var(--border-strong); transform: translateY(-2px); }
  .alliance-card .ac-rank { font-size: 10px; color: var(--text-dim); letter-spacing: 2px; text-transform: uppercase; margin-bottom: 4px; }
  .alliance-card .ac-name { font-family: 'Cinzel', serif; font-size: 18px; font-weight: 600; margin-bottom: 4px; }
  .alliance-card .ac-score { font-size: 32px; font-weight: 600; font-variant-numeric: tabular-nums; }
  .alliance-card .ac-members { font-size: 11px; color: var(--text-dim); margin-top: 6px; }
  .alliance-card.rank1 { border-width: 1px; }
  .alliance-card.rank1::after {
    content: '👑'; font-size: 18px;
    position: absolute; top: -12px; left: 50%; transform: translateX(-50%);
  }
  .alliance-card { position: relative; }

  /* Controls */
  .controls { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; margin-bottom: 18px; }
  .search-wrap { position: relative; flex: 1; min-width: 160px; max-width: 240px; }
  .search-wrap svg { position: absolute; left: 10px; top: 50%; transform: translateY(-50%); opacity: .4; pointer-events: none; }
  .search-wrap input {
    width: 100%; padding: 0 12px 0 34px; height: 36px;
    background: var(--deep2); border: 1px solid var(--border); border-radius: 8px;
    color: var(--text); font-size: 13px; font-family: 'Inter', sans-serif; outline: none; transition: border-color .2s;
  }
  .search-wrap input:focus { border-color: var(--ice-dark); }
  .search-wrap input::placeholder { color: var(--text-dim); }

  .pills { display: flex; gap: 6px; flex-wrap: wrap; }
  .pill {
    font-size: 12px; padding: 5px 14px; border-radius: 20px;
    border: 1px solid var(--border); background: transparent; color: var(--text-muted);
    cursor: pointer; font-family: 'Inter', sans-serif; transition: all .15s; white-space: nowrap;
  }
  .pill:hover { border-color: var(--border-strong); color: var(--text); }
  .pill.active { border-color: var(--ice-dark); background: rgba(74,158,196,0.15); color: var(--ice); }

  .round-ctrl {
    display: flex; align-items: center; gap: 8px;
    background: var(--deep2); border: 1px solid var(--border); border-radius: 8px; padding: 4px 8px;
  }
  .round-ctrl span { font-size: 12px; color: var(--text-muted); min-width: 68px; text-align: center; }
  .round-ctrl button {
    width: 22px; height: 22px; border-radius: 50%; border: 1px solid var(--border);
    background: transparent; color: var(--text); cursor: pointer; font-size: 14px;
    display: flex; align-items: center; justify-content: center; line-height: 1; transition: all .15s;
  }
  .round-ctrl button:hover { border-color: var(--ice-dark); color: var(--ice); }

  .btn-group { display: flex; gap: 8px; flex-wrap: wrap; margin-left: auto; }

  .btn-ice {
    display: flex; align-items: center; gap: 6px; padding: 0 14px; height: 36px;
    background: rgba(74,158,196,0.12); border: 1px solid var(--ice-dark); border-radius: 8px;
    color: var(--ice); font-size: 13px; font-family: 'Inter', sans-serif;
    cursor: pointer; transition: all .15s; white-space: nowrap;
  }
  .btn-ice:hover { background: rgba(74,158,196,0.22); }

  .btn-danger {
    display: flex; align-items: center; gap: 6px; padding: 0 14px; height: 36px;
    background: rgba(224,90,90,0.08); border: 1px solid rgba(224,90,90,0.4); border-radius: 8px;
    color: #e05a5a; font-size: 13px; font-family: 'Inter', sans-serif;
    cursor: pointer; transition: all .15s; white-space: nowrap;
  }
  .btn-danger:hover { background: rgba(224,90,90,0.18); }

  /* Table */
  .tbl-wrap { background: var(--deep2); border: 1px solid var(--border); border-radius: 14px; overflow: hidden; overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; font-size: 13px; min-width: 480px; }
  thead th {
    font-size: 10px; font-weight: 500; letter-spacing: 1.5px; text-transform: uppercase;
    color: var(--text-dim); padding: 12px 14px; text-align: left;
    border-bottom: 1px solid var(--border); background: var(--deep3); white-space: nowrap;
  }
  thead th.r { text-align: right; }
  tbody tr { border-bottom: 1px solid var(--border); transition: background .1s; }
  tbody tr:last-child { border-bottom: none; }
  tbody tr:hover { background: rgba(168,216,240,0.03); }
  td { padding: 10px 14px; vertical-align: middle; white-space: nowrap; }
  td.r { text-align: right; }

  .medal { font-size: 16px; }
  .rank-num { font-size: 11px; color: var(--text-dim); font-variant-numeric: tabular-nums; }

  .player-cell { display: flex; align-items: center; gap: 10px; }
  .alliance-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
  .player-name { font-size: 13px; }
  .player-id { font-size: 10px; color: var(--text-dim); font-family: monospace; }
  .alliance-tag {
    font-size: 10px; font-weight: 600; letter-spacing: 1px;
    padding: 2px 7px; border-radius: 4px; margin-left: 2px;
    opacity: 0.85;
  }
  .btn-edit {
    width: 26px; height: 26px; border-radius: 6px; border: 1px solid transparent;
    background: transparent; color: var(--text-dim); cursor: pointer; font-size: 13px;
    display: flex; align-items: center; justify-content: center; transition: all .15s;
  }
  .btn-edit:hover { border-color: var(--ice-dark); color: var(--ice); background: rgba(74,158,196,0.1); }
  .row-actions { display: flex; gap: 4px; align-items: center; }
  .score-inp {
    width: 44px; font-size: 12px; font-family: monospace; text-align: center; padding: 4px 2px;
    background: transparent; border: 1px solid transparent; border-radius: 6px; color: var(--text); transition: all .15s;
  }
  .score-inp:hover { border-color: var(--border); background: var(--deep3); }
  .score-inp:focus { border-color: var(--ice-dark); background: var(--deep3); outline: none; }
  .score-inp::placeholder { color: var(--text-dim); }
  /* hide number arrows */
  .score-inp::-webkit-outer-spin-button,
  .score-inp::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }
  .score-inp[type=number] { -moz-appearance: textfield; }

  .total-val { font-size: 14px; font-weight: 600; font-variant-numeric: tabular-nums; color: var(--ice); }
  .total-val.empty { color: var(--text-dim); font-weight: 400; font-size: 12px; }
  .btn-del {
    width: 26px; height: 26px; border-radius: 6px; border: 1px solid transparent;
    background: transparent; color: var(--text-dim); cursor: pointer; font-size: 16px;
    display: flex; align-items: center; justify-content: center; transition: all .15s; line-height: 1;
  }
  .btn-del:hover { border-color: var(--danger); color: var(--danger); background: rgba(224,90,90,0.1); }

  .empty-state { text-align: center; padding: 40px; color: var(--text-dim); font-size: 13px; }

  /* Modals */
  .modal-overlay {
    display: none; position: fixed; inset: 0;
    background: rgba(11,30,46,0.88); z-index: 100; align-items: center; justify-content: center;
  }
  .modal-overlay.open { display: flex; }
  .modal {
    background: var(--deep2); border: 1px solid var(--border-strong);
    border-radius: 16px; padding: 28px; width: 380px; animation: fadeUp .2s ease;
  }
  @keyframes fadeUp { from { opacity:0; transform:translateY(12px); } to { opacity:1; transform:translateY(0); } }
  .modal h3 { font-family: 'Cinzel', serif; font-size: 16px; margin-bottom: 20px; color: var(--ice); }
  .field { margin-bottom: 14px; }
  .field label { display: block; font-size: 11px; color: var(--text-dim); letter-spacing: 1px; text-transform: uppercase; margin-bottom: 6px; }
  .field input, .field select {
    width: 100%; padding: 0 12px; height: 38px;
    background: var(--deep3); border: 1px solid var(--border); border-radius: 8px;
    color: var(--text); font-size: 13px; font-family: 'Inter', sans-serif; outline: none; transition: border-color .2s;
  }
  .field input:focus, .field select:focus { border-color: var(--ice-dark); }
  .field select option { background: var(--deep2); }
  .modal-actions { display: flex; gap: 10px; margin-top: 20px; justify-content: flex-end; }
  .btn-cancel {
    padding: 0 16px; height: 36px; border: 1px solid var(--border); border-radius: 8px;
    background: transparent; color: var(--text-muted); font-size: 13px; font-family: 'Inter', sans-serif; cursor: pointer; transition: all .15s;
  }
  .btn-cancel:hover { border-color: var(--border-strong); color: var(--text); }
  .btn-confirm {
    padding: 0 16px; height: 36px; border: 1px solid var(--ice-dark); border-radius: 8px;
    background: rgba(74,158,196,0.15); color: var(--ice); font-size: 13px; font-family: 'Inter', sans-serif; cursor: pointer; transition: all .15s;
  }
  .btn-confirm:hover { background: rgba(74,158,196,0.28); }
  .alliance-color-row { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 6px; }
  .color-opt {
    width: 28px; height: 28px; border-radius: 50%; cursor: pointer;
    border: 2px solid transparent; transition: all .15s; flex-shrink: 0;
  }
  .color-opt.selected { border-color: white; transform: scale(1.15); }

  /* Save banner */
  .save-banner {
    position: fixed; bottom: 20px; right: 20px; z-index: 200;
    background: var(--deep2); border: 1px solid #4caf7d; border-radius: 10px;
    padding: 10px 18px; font-size: 13px; color: #4caf7d;
    display: flex; align-items: center; gap: 8px;
    opacity: 0; pointer-events: none; transition: opacity .3s;
  }
  .save-banner.show { opacity: 1; }

  ::-webkit-scrollbar { width: 6px; height: 6px; }
  ::-webkit-scrollbar-track { background: transparent; }
  ::-webkit-scrollbar-thumb { background: var(--steel2); border-radius: 3px; }

  @media (max-width: 600px) {
    .controls { gap: 8px; }
    .btn-group { margin-left: 0; }
  }
</style>
</head>
<body>

<canvas id="snow"></canvas>

<div class="container">

  <header>
    <div class="logo-sub">Alliance Scoreboard</div>
    <div class="header-title">Whiteout <span>Survival</span></div>
  </header>

  <!-- Game name hero -->
  <div class="game-hero" id="game-hero" onclick="editGameName()">
    <div class="game-hero-label">Mini-game</div>
    <div class="game-hero-name empty" id="game-display">Click to enter the mini-game name…</div>
    <div class="game-hero-input-wrap" id="game-input-wrap">
      <input type="text" class="game-hero-input" id="game-input" placeholder="Mini-game name…"
        onblur="saveGameName()" onkeydown="if(event.key==='Enter')saveGameName()">
    </div>
    <div class="game-hero-underline" id="game-underline"></div>
    <div class="game-hero-hint" id="game-hint">click to edit</div>
  </div>

  <!-- Alliance totals -->
  <div class="alliance-summary" id="alliance-summary"></div>

  <!-- Controls -->
  <div class="controls">
    <div class="search-wrap">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>
      <input type="text" id="search" placeholder="Search player…" oninput="render()">
    </div>
    <div class="pills" id="alliance-pills">
      <button class="pill active" data-a="" onclick="setAlliance(this)">All</button>
    </div>
    <div class="round-ctrl">
      <button onclick="chM(-1)" title="Remove round">−</button>
      <span id="m-label">4 rounds</span>
      <button onclick="chM(1)" title="Add round">+</button>
    </div>
    <div class="btn-group">
      <button class="btn-ice" onclick="openPlayerModal()">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M12 5v14M5 12h14"/></svg>
        Add player
      </button>
      <button class="btn-ice" onclick="openAllianceModal()">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M12 5v14M5 12h14"/></svg>
        Add alliance
      </button>
      <button class="btn-danger" onclick="confirmReset()">
        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="1 4 1 10 7 10"/><path d="M3.51 15a9 9 0 1 0 .49-4.95"/></svg>
        Reset scores
      </button>
    </div>
  </div>

  <!-- Table -->
  <div class="tbl-wrap">
    <table>
      <thead id="thead"></thead>
      <tbody id="tbody"></tbody>
    </table>
  </div>

</div>

<!-- Save banner -->
<div class="save-banner" id="save-banner">✓ Auto-saved</div>

<!-- Add Player Modal -->
<div class="modal-overlay" id="player-modal">
  <div class="modal">
    <h3>Add a player</h3>
    <div class="field">
      <label>Username</label>
      <input type="text" id="new-pseudo" placeholder="Player name">
    </div>
    <div class="field">
      <label>ID (optional)</label>
      <input type="text" id="new-id" placeholder="e.g. 417181020">
    </div>
    <div class="field">
      <label>Alliance</label>
      <select id="new-alliance"></select>
    </div>
    <div class="modal-actions">
      <button class="btn-cancel" onclick="closePlayerModal()">Cancel</button>
      <button class="btn-confirm" onclick="addPlayer()">Add</button>
    </div>
  </div>
</div>

<!-- Add Alliance Modal -->
<div class="modal-overlay" id="alliance-modal">
  <div class="modal">
    <h3>Add an alliance</h3>
    <div class="field">
      <label>Name</label>
      <input type="text" id="new-alliance-name" placeholder="e.g. WAR" maxlength="8">
    </div>
    <div class="field">
      <label>Color</label>
      <div class="alliance-color-row" id="color-row"></div>
    </div>
    <div class="modal-actions">
      <button class="btn-cancel" onclick="closeAllianceModal()">Cancel</button>
      <button class="btn-confirm" onclick="addAlliance()">Add</button>
    </div>
  </div>
</div>

<!-- Edit Player Modal -->
<div class="modal-overlay" id="edit-modal">
  <div class="modal">
    <h3>Edit player</h3>
    <div class="field">
      <label>Username</label>
      <input type="text" id="edit-pseudo" placeholder="Player name">
    </div>
    <div class="field">
      <label>ID (optional)</label>
      <input type="text" id="edit-id" placeholder="e.g. 417181020">
    </div>
    <div class="field">
      <label>Alliance</label>
      <select id="edit-alliance"></select>
    </div>
    <div class="modal-actions">
      <button class="btn-cancel" onclick="closeEditModal()">Cancel</button>
      <button class="btn-confirm" onclick="saveEditPlayer()">Save</button>
    </div>
  </div>
</div>

<script>
// ——— Palette ———
const PALETTE = ['#4a9ec4','#f0b429','#e05a5a','#4caf7d','#8b7fd4','#e07a5f','#3d9be9','#f4a261','#a8dadc','#c77dff'];
let selectedColor = PALETTE[0];

// ——— State ———
const STORAGE_KEY = 'ws_scoreboard_v2';

function defaultState() {
  return {
    gameName: '',
    nM: 4,
    alliances: [
      { name: 'ANG', color: '#4a9ec4' },
      { name: 'SUN', color: '#f0b429' },
      { name: 'CAT', color: '#e05a5a' },
    ],
    players: [
      {a:'ANG', n:'Cakes',       id:'417181020', s:[]},
      {a:'ANG', n:'Lilith',      id:'',          s:[]},
      {a:'ANG', n:'Lamb',        id:'',          s:[]},
      {a:'ANG', n:'Kath',        id:'',          s:[]},
      {a:'ANG', n:'Anastasia',   id:'',          s:[]},
      {a:'ANG', n:'Attacker',    id:'',          s:[]},
      {a:'ANG', n:'Shemus',      id:'',          s:[]},
      {a:'ANG', n:'Grindenwald', id:'',          s:[]},
      {a:'ANG', n:'Lordsnow',    id:'',          s:[]},
      {a:'ANG', n:'Honorato',    id:'',          s:[]},
      {a:'ANG', n:'Herb',        id:'',          s:[]},
      {a:'ANG', n:'Nica',        id:'',          s:[]},
      {a:'ANG', n:'Sonic',       id:'',          s:[]},
      {a:'ANG', n:'Charlie',     id:'',          s:[]},
      {a:'ANG', n:'Mav',         id:'',          s:[]},
      {a:'SUN', n:'Turk',        id:'',          s:[]},
      {a:'SUN', n:'Venom',       id:'',          s:[]},
      {a:'SUN', n:'Blue Heart',  id:'',          s:[]},
      {a:'SUN', n:'Bebe',        id:'',          s:[]},
      {a:'SUN', n:'Rabbit',      id:'',          s:[]},
      {a:'SUN', n:'BananaPeel',  id:'',          s:[]},
      {a:'SUN', n:'Dante',       id:'',          s:[]},
      {a:'SUN', n:'Dud',         id:'',          s:[]},
      {a:'SUN', n:'LRN',         id:'',          s:[]},
      {a:'SUN', n:'Krabs',       id:'',          s:[]},
      {a:'SUN', n:'CTU',         id:'',          s:[]},
      {a:'SUN', n:'Gotti',       id:'364494831', s:[]},
      {a:'CAT', n:'Kaapo',       id:'368442589', s:[]},
      {a:'CAT', n:'Kylex',       id:'368442589', s:[]},
      {a:'CAT', n:'Dydy',        id:'368442589', s:[]},
      {a:'CAT', n:'Nova',        id:'368442589', s:[]},
      {a:'CAT', n:'Minnt',       id:'368442589', s:[]},
      {a:'CAT', n:'Waffles',     id:'420893549', s:[6]},
      {a:'CAT', n:'JosephFrost', id:'420893549', s:[]},
      {a:'CAT', n:'FFS',         id:'420893549', s:[]},
      {a:'CAT', n:'RealMo',      id:'416083125', s:[1,2,5,2]},
      {a:'CAT', n:'MooCowTalor', id:'416213947', s:[5,1,2,2]},
    ]
  };
}

let state;
let aFilter = '';
let saveTimer = null;

function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) { state = JSON.parse(raw); return; }
  } catch(e) {}
  state = defaultState();
}

function saveState() {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }
  catch(e) {}
  const b = document.getElementById('save-banner');
  b.classList.add('show');
  clearTimeout(saveTimer);
  saveTimer = setTimeout(() => b.classList.remove('show'), 1800);
}

// ——— Snowflakes ———
(function() {
  const canvas = document.getElementById('snow');
  const ctx = canvas.getContext('2d');
  let flakes = [];
  function resize() { canvas.width = window.innerWidth; canvas.height = window.innerHeight; }
  window.addEventListener('resize', resize); resize();
  for (let i = 0; i < 80; i++) flakes.push({
    x: Math.random() * window.innerWidth, y: Math.random() * window.innerHeight,
    r: Math.random() * 2 + 0.5, d: Math.random() * 0.4 + 0.1, drift: (Math.random() - 0.5) * 0.3,
  });
  function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = '#a8d8f0';
    flakes.forEach(f => {
      ctx.beginPath(); ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2); ctx.fill();
      f.y += f.d; f.x += f.drift;
      if (f.y > canvas.height) { f.y = -5; f.x = Math.random() * canvas.width; }
      if (f.x > canvas.width) f.x = 0;
      if (f.x < 0) f.x = canvas.width;
    });
    requestAnimationFrame(draw);
  }
  draw();
})();

// ——— Helpers ———
function tot(p) { return p.s.reduce((a, b) => a + (b || 0), 0); }
function hasScore(p) { return p.s.some(x => x !== null && x !== undefined && x !== ''); }
function allianceColor(name) { const a = state.alliances.find(x => x.name === name); return a ? a.color : '#888'; }

function setS(i, m, v) {
  while (state.players[i].s.length <= m) state.players[i].s.push(null);
  state.players[i].s[m] = v === '' ? null : parseInt(v, 10);
  const el = document.getElementById('t' + i);
  if (el) {
    const p = state.players[i];
    if (hasScore(p)) { el.textContent = tot(p); el.className = 'total-val'; }
    else { el.textContent = '—'; el.className = 'total-val empty'; }
  }
  updateAllianceSummary();
  saveState();
}

// ——— Game name ———
function applyGameName(val) {
  const display = document.getElementById('game-display');
  const underline = document.getElementById('game-underline');
  if (val) {
    display.textContent = val;
    display.className = 'game-hero-name';
    underline.style.opacity = '0.6';
  } else {
    display.textContent = 'Click to enter the mini-game name…';
    display.className = 'game-hero-name empty';
    underline.style.opacity = '0.2';
  }
}

function editGameName() {
  const display = document.getElementById('game-display');
  const inputWrap = document.getElementById('game-input-wrap');
  const input = document.getElementById('game-input');
  const hint = document.getElementById('game-hint');
  input.value = state.gameName || '';
  display.style.display = 'none';
  hint.style.display = 'none';
  inputWrap.style.display = 'flex';
  input.focus();
}

function saveGameName() {
  const display = document.getElementById('game-display');
  const inputWrap = document.getElementById('game-input-wrap');
  const input = document.getElementById('game-input');
  const hint = document.getElementById('game-hint');
  state.gameName = input.value.trim();
  applyGameName(state.gameName);
  inputWrap.style.display = 'none';
  display.style.display = '';
  hint.style.display = '';
  saveState();
}

// ——— Alliance summary ———
function updateAllianceSummary() {
  const scores = state.alliances.map(al => {
    const members = state.players.filter(p => p.a === al.name);
    const total = members.reduce((sum, p) => sum + tot(p), 0);
    const scored = members.filter(hasScore).length;
    return { al, total, members: members.length, scored };
  }).sort((a, b) => b.total - a.total);

  const wrap = document.getElementById('alliance-summary');
  wrap.innerHTML = scores.map(({ al, total, members, scored }, idx) => {
    const rankLabel = idx === 0 ? '🥇 1st place' : idx === 1 ? '🥈 2nd place' : idx === 2 ? '🥉 3rd place' : `#${idx+1}`;
    return `<div class="alliance-card" style="border-top: 3px solid ${al.color}">
      <div class="ac-rank">${rankLabel}</div>
      <div class="ac-name" style="color:${al.color}">${al.name}</div>
      <div class="ac-score" style="color:${al.color}">${total}</div>
      <div class="ac-members">${scored}/${members} players scored</div>
    </div>`;
  }).join('');
}

// ——— Alliance pills ———
function updatePills() {
  const wrap = document.getElementById('alliance-pills');
  const allBtn = `<button class="pill${aFilter===''?' active':''}" data-a="" onclick="setAlliance(this)">All</button>`;
  const alBtns = state.alliances.map(al =>
    `<button class="pill${aFilter===al.name?' active':''}" data-a="${al.name}" onclick="setAlliance(this)"
      style="${aFilter===al.name?'border-color:'+al.color+';background:'+al.color+'22;color:'+al.color:''}">${al.name}</button>`
  ).join('');
  wrap.innerHTML = allBtn + alBtns;
}

function setAlliance(el) {
  aFilter = el.dataset.a;
  updatePills();
  render();
}

// ——— Round control ———
function chM(d) {
  state.nM = Math.max(1, state.nM + d);
  document.getElementById('m-label').textContent = state.nM + ' round' + (state.nM > 1 ? 's' : '');
  saveState();
  render();
}

// ——— Render table ———
const MEDALS = ['🥇','🥈','🥉'];

function render() {
  document.getElementById('m-label').textContent = state.nM + ' round' + (state.nM > 1 ? 's' : '');
  const q = document.getElementById('search').value.toLowerCase();
  let list = state.players.map((p, i) => ({ p, i })).filter(({ p }) => {
    if (aFilter && p.a !== aFilter) return false;
    if (q && !p.n.toLowerCase().includes(q) && !(p.id || '').includes(q)) return false;
    return true;
  }).sort((a, b) => tot(b.p) - tot(a.p));

  let h = '<tr><th style="width:36px"></th><th>Player</th>';
  for (let m = 0; m < state.nM; m++) h += `<th class="r" style="width:54px">Round ${m+1}</th>`;
  h += '<th class="r" style="width:60px">Total</th><th style="width:36px"></th></tr>';
  document.getElementById('thead').innerHTML = h;

  const tb = document.getElementById('tbody');
  tb.innerHTML = '';

  if (list.length === 0) {
    const tr = document.createElement('tr');
    tr.innerHTML = `<td colspan="${state.nM + 4}" class="empty-state">No players found.</td>`;
    tb.appendChild(tr);
    updateAllianceSummary();
    return;
  }

  list.forEach(({ p, i }, rank) => {
    const tr = document.createElement('tr');
    const col = allianceColor(p.a);
    const rankCell = rank < 3
      ? `<span class="medal">${MEDALS[rank]}</span>`
      : `<span class="rank-num">${rank + 1}</span>`;

    let c = `<td>${rankCell}</td>`;
    c += `<td><div class="player-cell">
      <span class="alliance-dot" style="background:${col}"></span>
      <div>
        <div class="player-name" style="display:flex;align-items:center;gap:6px">
          ${p.n}
          <span class="alliance-tag" style="color:${col};background:${col}22">${p.a}</span>
        </div>
        ${p.id ? `<div class="player-id">#${p.id}</div>` : ''}
      </div>
    </div></td>`;
    for (let m = 0; m < state.nM; m++) {
      const v = p.s[m] != null ? p.s[m] : '';
      c += `<td class="r"><input type="number" class="score-inp" value="${v}" placeholder="—" min="0"
        oninput="setS(${i},${m},this.value)"></td>`;
    }
    const tv = hasScore(p) ? tot(p) : '—';
    const tc = hasScore(p) ? 'total-val' : 'total-val empty';
    c += `<td class="r"><span class="${tc}" id="t${i}">${tv}</span></td>`;
    c += `<td><div class="row-actions">
      <button class="btn-edit" onclick="openEditModal(${i})" title="Edit player">✎</button>
      <button class="btn-del" onclick="deletePlayer(${i})" title="Remove player">×</button>
    </div></td>`;
    tr.innerHTML = c;
    tb.appendChild(tr);
  });

  updateAllianceSummary();
}

// ——— Edit player ———
let editIndex = -1;
function openEditModal(i) {
  editIndex = i;
  const p = state.players[i];
  document.getElementById('edit-pseudo').value = p.n;
  document.getElementById('edit-id').value = p.id || '';
  const sel = document.getElementById('edit-alliance');
  sel.innerHTML = state.alliances.map(a => `<option value="${a.name}"${a.name===p.a?' selected':''}>${a.name}</option>`).join('');
  document.getElementById('edit-modal').classList.add('open');
  setTimeout(() => document.getElementById('edit-pseudo').focus(), 50);
}
function closeEditModal() { document.getElementById('edit-modal').classList.remove('open'); editIndex = -1; }
function saveEditPlayer() {
  if (editIndex < 0) return;
  const pseudo = document.getElementById('edit-pseudo').value.trim();
  if (!pseudo) return;
  state.players[editIndex].n = pseudo;
  state.players[editIndex].id = document.getElementById('edit-id').value.trim();
  state.players[editIndex].a = document.getElementById('edit-alliance').value;
  closeEditModal();
  saveState();
  render();
}

// ——— Add / Delete player ———
function openPlayerModal() {
  const sel = document.getElementById('new-alliance');
  sel.innerHTML = state.alliances.map(a => `<option value="${a.name}">${a.name}</option>`).join('');
  document.getElementById('player-modal').classList.add('open');
  setTimeout(() => document.getElementById('new-pseudo').focus(), 50);
}
function closePlayerModal() {
  document.getElementById('player-modal').classList.remove('open');
  document.getElementById('new-pseudo').value = '';
  document.getElementById('new-id').value = '';
}
function addPlayer() {
  const pseudo = document.getElementById('new-pseudo').value.trim();
  if (!pseudo) return;
  state.players.push({
    a: document.getElementById('new-alliance').value,
    n: pseudo,
    id: document.getElementById('new-id').value.trim(),
    s: []
  });
  closePlayerModal();
  saveState();
  render();
}
function deletePlayer(i) {
  if (!confirm(`Remove ${state.players[i].n}?`)) return;
  state.players.splice(i, 1);
  saveState();
  render();
}

// ——— Reset scores ———
function confirmReset() {
  if (!confirm('Reset all scores? Player names and alliances will be kept.')) return;
  state.players.forEach(p => p.s = []);
  saveState();
  render();
}

// ——— Add Alliance ———
function openAllianceModal() {
  document.getElementById('new-alliance-name').value = '';
  selectedColor = PALETTE[state.alliances.length % PALETTE.length];
  renderColorPicker();
  document.getElementById('alliance-modal').classList.add('open');
  setTimeout(() => document.getElementById('new-alliance-name').focus(), 50);
}
function closeAllianceModal() { document.getElementById('alliance-modal').classList.remove('open'); }
function renderColorPicker() {
  document.getElementById('color-row').innerHTML = PALETTE.map(c =>
    `<div class="color-opt${c===selectedColor?' selected':''}" style="background:${c}" onclick="selectColor('${c}')"></div>`
  ).join('');
}
function selectColor(c) { selectedColor = c; renderColorPicker(); }
function addAlliance() {
  const name = document.getElementById('new-alliance-name').value.trim().toUpperCase();
  if (!name || state.alliances.find(a => a.name === name)) return;
  state.alliances.push({ name, color: selectedColor });
  closeAllianceModal();
  saveState();
  updatePills();
  updateAllianceSummary();
}

// Modal close on backdrop click
document.getElementById('player-modal').addEventListener('click', function(e) { if (e.target === this) closePlayerModal(); });
document.getElementById('alliance-modal').addEventListener('click', function(e) { if (e.target === this) closeAllianceModal(); });
document.getElementById('edit-modal').addEventListener('click', function(e) { if (e.target === this) closeEditModal(); });

// Enter to confirm modals
document.addEventListener('keydown', e => {
  if (e.key === 'Escape') { closePlayerModal(); closeAllianceModal(); closeEditModal(); }
  if (e.key === 'Enter') {
    if (document.getElementById('player-modal').classList.contains('open')) addPlayer();
    if (document.getElementById('alliance-modal').classList.contains('open')) addAlliance();
    if (document.getElementById('edit-modal').classList.contains('open')) saveEditPlayer();
  }
});

// ——— Init ———
loadState();
applyGameName(state.gameName);
updatePills();
render();
</script>
</body>
</html>
