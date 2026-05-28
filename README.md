# keyword-search-volume[keyword-search-volume (1).html](https://github.com/user-attachments/files/28337895/keyword-search-volume.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Keyword Research</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<style>
  /* DM Sans removed — replaced with a clean geometric sans stack that renders natively */
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Segoe UI', 'Helvetica Neue', Arial, sans-serif;
    background: #f0f4fa;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 32px 16px 60px;
  }

  .hint-bar {
    width: 100%;
    max-width: 860px;
    background: #1a1a2e;
    color: #a0b8e0;
    font-size: 12px;
    text-align: center;
    padding: 9px 16px;
    border-radius: 10px 10px 0 0;
    letter-spacing: 0.3px;
  }

  .card {
    width: 100%;
    max-width: 860px;
    background: #fff;
    border-radius: 0 0 16px 16px;
    overflow: hidden;
    box-shadow: 0 8px 40px rgba(13,43,92,0.13);
  }

  .card-header {
    background: #0d2b5c;
    padding: 20px 28px;
    display: flex;
    align-items: center;
    gap: 16px;
  }

  .logo-circle {
    width: 58px; height: 58px;
    border-radius: 50%;
    background: #fff;
    border: 2px solid #a0b8e0;
    display: flex; align-items: center; justify-content: center;
    font-size: 24px;
    flex-shrink: 0;
    cursor: pointer;
    overflow: hidden;
    position: relative;
    transition: border-color .2s;
  }
  .logo-circle:hover { border-color: #4fa3e8; }
  .logo-circle img { width: 100%; height: 100%; object-fit: cover; border-radius: 50%; }

  .site-label {
    font-size: 22px;
    font-weight: 500;
    color: #fff;
  }
  .site-label span {
    color: #4fa3e8;
    outline: none;
    cursor: text;
    border-bottom: 1px dashed transparent;
    transition: border-color .2s;
    padding: 0 2px;
  }
  .site-label span:hover, .site-label span:focus { border-bottom-color: #4fa3e8; }

  .table-head {
    background: #0d2b5c;
    display: grid;
    grid-template-columns: 80px 1fr 200px 160px;
    border-top: 1px solid #1e3f7a;
  }
  .th {
    color: #c8d8f0;
    font-size: 13px;
    font-weight: 500;
    padding: 14px 18px;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    gap: 6px;
  }
  .th:nth-child(2) { justify-content: flex-start; }

  .kw-row {
    display: grid;
    grid-template-columns: 80px 1fr 200px 160px;
    border-bottom: 1px solid #e8eef8;
    transition: background .15s;
    align-items: center;
    min-height: 62px;
    position: relative;
  }
  .kw-row:last-child { border-bottom: none; }
  .kw-row:hover { background: #f7faff; }

  .cell-sl {
    display: flex; align-items: center; justify-content: center;
    padding: 14px 8px;
  }
  .sl-bubble {
    width: 38px; height: 38px;
    border-radius: 50%;
    background: #e8eef8;
    color: #0d2b5c;
    font-weight: 600;
    font-size: 14px;
    display: flex; align-items: center; justify-content: center;
  }

  .cell-kw {
    padding: 14px 18px 14px 14px;
    border-left: 3px solid #3a7bd5;
    font-weight: 500;
    color: #1a1a2e;
    font-size: 14px;
    outline: none;
    cursor: text;
    min-width: 0;
    word-break: break-word;
  }
  .cell-kw:focus { background: #f0f6ff; }
  .cell-kw.highlight { color: #2a9a5a; }

  .cell-vol {
    display: flex; align-items: center; justify-content: center;
    gap: 8px;
    padding: 14px 12px;
  }
  .vol-badge {
    background: #dbeeff;
    color: #185fa5;
    border-radius: 20px;
    padding: 6px 14px;
    font-weight: 500;
    font-size: 13px;
    cursor: pointer;
    white-space: nowrap;
    outline: none;
    user-select: none;
    transition: background .15s, transform .1s;
  }
  .vol-badge:hover { background: #c5e2ff; transform: scale(1.04); }
  .vol-badge[contenteditable="true"]:focus { background: #b8d8ff; outline: 2px solid #3a7bd5; outline-offset: 1px; }
  .trend-arrow {
    color: #3a7bd5;
    font-size: 16px;
    cursor: pointer;
    user-select: none;
    transition: transform .15s;
    display: inline-block;
  }
  .trend-arrow:hover { transform: scale(1.3); }
  .trend-arrow.down { transform: rotate(90deg); color: #cc3300; }
  .trend-arrow.flat { transform: rotate(45deg); color: #888; }

  .cell-comp {
    display: flex; align-items: center; justify-content: center;
    padding: 14px 18px;
  }
  .comp-badge {
    border-radius: 8px;
    padding: 7px 20px;
    font-weight: 600;
    font-size: 13px;
    cursor: pointer;
    user-select: none;
    transition: opacity .15s, transform .1s;
    white-space: nowrap;
  }
  .comp-badge:hover { opacity: .85; transform: scale(1.04); }
  .comp-high   { background: #ffe5e5; color: #cc0000; }
  .comp-medium { background: #fff0e0; color: #cc6600; }
  .comp-low    { background: #e6f9ee; color: #1a7a3a; }

  .cell-del {
    display: none;
    position: absolute;
    right: 10px;
    top: 50%;
    transform: translateY(-50%);
    background: #ffecec;
    border: none;
    border-radius: 50%;
    width: 26px; height: 26px;
    cursor: pointer;
    font-size: 14px;
    color: #cc0000;
    align-items: center; justify-content: center;
    transition: background .15s;
    z-index: 2;
  }
  .kw-row:hover .cell-del { display: flex; }

  .add-row-btn {
    width: 100%;
    background: #f7faff;
    border: none;
    border-top: 1px solid #e8eef8;
    padding: 16px;
    color: #7090c0;
    font-size: 13px;
    font-family: inherit;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    transition: background .15s, color .15s;
    letter-spacing: .3px;
  }
  .add-row-btn:hover { background: #eaf2ff; color: #185fa5; }
  .add-row-btn::before { content: '+'; font-size: 18px; font-weight: 600; }

  .export-bar {
    margin-top: 18px;
    display: flex; gap: 10px; justify-content: flex-end;
    width: 100%; max-width: 860px;
  }
  .btn {
    padding: 9px 20px;
    border-radius: 8px;
    border: none;
    font-family: inherit;
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
    transition: opacity .15s, transform .1s;
    display: flex; align-items: center; gap: 6px;
  }
  .btn:hover { opacity: .87; transform: translateY(-1px); }
  .btn-primary   { background: #0d2b5c; color: #fff; }
  .btn-secondary { background: #e8eef8; color: #0d2b5c; }
  .btn-green     { background: #1a7a3a; color: #fff; }

  #logo-upload { display: none; }

  /* PNG export: hide UI chrome */
  body.exporting .hint-bar,
  body.exporting .export-bar,
  body.exporting .add-row-btn,
  body.exporting .cell-del { display: none !important; }
  body.exporting .card { border-radius: 16px; }
  body.exporting .kw-row:hover { background: transparent; }

  @media (max-width: 600px) {
    .table-head, .kw-row { grid-template-columns: 52px 1fr 130px 110px; }
    .th, .cell-vol, .cell-comp { padding: 12px 8px; }
    .cell-kw { padding: 12px 8px 12px 10px; }
  }
</style>
</head>
<body>

<div class="hint-bar">
  ✏️ Click any cell to edit &nbsp;•&nbsp; Click competition badge to cycle levels &nbsp;•&nbsp; Click ↗ to change trend &nbsp;•&nbsp; Hover row to delete &nbsp;•&nbsp; Click + to add rows
</div>

<div class="card" id="export-card">
  <div class="card-header">
    <div class="logo-circle" onclick="document.getElementById('logo-upload').click()" title="Click to upload logo">
      <span id="logo-icon">🌐</span>
    </div>
    <input type="file" id="logo-upload" accept="image/*">
    <div class="site-label">
      Website:&nbsp;<span contenteditable="true" spellcheck="false" id="site-name">lnsel.com</span>
    </div>
  </div>

  <div class="table-head">
    <div class="th">Sl No.</div>
    <div class="th">Primary Keywords</div>
    <div class="th">Google UK –<br>Avg. monthly searches</div>
    <div class="th">Competition</div>
  </div>

  <div class="table-body" id="table-body"></div>
  <button class="add-row-btn" onclick="addRow()">Add keyword row</button>
</div>

<div class="export-bar">
  <button class="btn btn-secondary" onclick="exportCSV()">⬇ Export CSV</button>
  <button class="btn btn-primary"   onclick="saveHTML()">⬇ Save as HTML</button>
  <button class="btn btn-green"     onclick="exportPNG()">⬇ Download as PNG</button>
</div>

<div id="toast" style="
  display:none; position:fixed; bottom:28px; left:50%; transform:translateX(-50%);
  background:#0d2b5c; color:#fff; padding:10px 22px; border-radius:30px;
  font-size:13px; font-family:inherit; z-index:9999;
  box-shadow:0 4px 18px rgba(0,0,0,.25); pointer-events:none;
"></div>

<script>
const COMP_CYCLE = ['High', 'Medium', 'Low'];
const COMP_CLASS = { High: 'comp-high', Medium: 'comp-medium', Low: 'comp-low' };

let rows = [
  { kw: 'wedding venues sussex',      vol: '1K – 10K', trend: 'up', comp: 'High',   highlight: false },
  { kw: 'wedding venues East sussex', vol: '100 – 1K', trend: 'up', comp: 'Medium', highlight: false },
  { kw: 'wedding venues West sussex', vol: '100 – 1K', trend: 'up', comp: 'High',   highlight: false },
];

function render() {
  const body = document.getElementById('table-body');
  body.innerHTML = '';
  rows.forEach((r, i) => {
    const row = document.createElement('div');
    row.className = 'kw-row';

    const slCell = document.createElement('div');
    slCell.className = 'cell-sl';
    slCell.innerHTML = `<div class="sl-bubble">${i + 1}</div>`;

    const kwCell = document.createElement('div');
    kwCell.className = 'cell-kw' + (r.highlight ? ' highlight' : '');
    kwCell.contentEditable = 'true';
    kwCell.spellcheck = false;
    kwCell.textContent = r.kw;
    kwCell.addEventListener('input', () => { rows[i].kw = kwCell.textContent; });
    kwCell.addEventListener('keydown', e => { if (e.key === 'Enter') { e.preventDefault(); kwCell.blur(); } });

    const volCell = document.createElement('div');
    volCell.className = 'cell-vol';
    const badge = document.createElement('div');
    badge.className = 'vol-badge';
    badge.contentEditable = 'true';
    badge.spellcheck = false;
    badge.textContent = r.vol;
    badge.addEventListener('input', () => { rows[i].vol = badge.textContent; });
    badge.addEventListener('keydown', e => { if (e.key === 'Enter') { e.preventDefault(); badge.blur(); } });

    const arrow = document.createElement('span');
    arrow.className = `trend-arrow${r.trend === 'down' ? ' down' : r.trend === 'flat' ? ' flat' : ''}`;
    arrow.title = 'Click to change trend';
    arrow.textContent = '↗';
    arrow.addEventListener('click', () => {
      const t = ['up', 'flat', 'down'];
      rows[i].trend = t[(t.indexOf(rows[i].trend) + 1) % 3];
      render();
    });
    volCell.appendChild(badge);
    volCell.appendChild(arrow);

    const compCell = document.createElement('div');
    compCell.className = 'cell-comp';
    const compBadge = document.createElement('div');
    compBadge.className = `comp-badge ${COMP_CLASS[r.comp]}`;
    compBadge.textContent = r.comp;
    compBadge.title = 'Click to cycle: High → Medium → Low';
    compBadge.addEventListener('click', () => {
      rows[i].comp = COMP_CYCLE[(COMP_CYCLE.indexOf(rows[i].comp) + 1) % 3];
      render();
    });
    compCell.appendChild(compBadge);

    const delBtn = document.createElement('button');
    delBtn.className = 'cell-del';
    delBtn.textContent = '✕';
    delBtn.title = 'Delete row';
    delBtn.addEventListener('click', () => { rows.splice(i, 1); render(); });

    row.appendChild(slCell);
    row.appendChild(kwCell);
    row.appendChild(volCell);
    row.appendChild(compCell);
    row.appendChild(delBtn);
    body.appendChild(row);
  });
}

function addRow() {
  rows.push({ kw: 'New keyword', vol: '100 – 1K', trend: 'up', comp: 'Medium', highlight: false });
  render();
  setTimeout(() => {
    const kwCells = document.querySelectorAll('.cell-kw');
    const last = kwCells[kwCells.length - 1];
    last.focus();
    const range = document.createRange();
    range.selectNodeContents(last);
    window.getSelection().removeAllRanges();
    window.getSelection().addRange(range);
  }, 50);
}

document.getElementById('logo-upload').addEventListener('change', function () {
  const file = this.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = e => {
    const icon = document.getElementById('logo-icon');
    icon.innerHTML = '';
    const img = document.createElement('img');
    img.src = e.target.result;
    icon.appendChild(img);
  };
  reader.readAsDataURL(file);
});

function toast(msg, dur = 2400) {
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.style.display = 'block';
  el.style.opacity = '1';
  clearTimeout(toast._t);
  toast._t = setTimeout(() => {
    el.style.transition = 'opacity .4s';
    el.style.opacity = '0';
    setTimeout(() => { el.style.display = 'none'; el.style.transition = ''; }, 420);
  }, dur);
}

function exportCSV() {
  const site = document.getElementById('site-name').textContent;
  let csv = 'Sl No.,Primary Keywords,Google UK Avg. Monthly Searches,Competition\n';
  rows.forEach((r, i) => { csv += `${i + 1},"${r.kw}","${r.vol}","${r.comp}"\n`; });
  download(new Blob([csv], { type: 'text/csv' }), `keyword-research-${site}.csv`);
  toast('✅ CSV exported');
}

function saveHTML() {
  download(new Blob([document.documentElement.outerHTML], { type: 'text/html' }), 'keyword-research.html');
  toast('✅ HTML saved');
}

async function exportPNG() {
  const site = document.getElementById('site-name').textContent.trim() || 'keyword-research';
  const card = document.getElementById('export-card');

  document.body.classList.add('exporting');
  document.activeElement && document.activeElement.blur();

  await new Promise(r => setTimeout(r, 80));

  try {
    const canvas = await html2canvas(card, {
      scale: 2,
      useCORS: true,
      allowTaint: true,
      backgroundColor: '#ffffff',
      logging: false,
    });

    canvas.toBlob(blob => {
      if (!blob) { toast('❌ Failed to generate PNG'); return; }
      download(blob, `keyword-research-${site}.png`);
      toast('🖼 PNG saved!');
    }, 'image/png');
  } catch(e) {
    toast('❌ Export error: ' + e.message);
    console.error(e);
  } finally {
    document.body.classList.remove('exporting');
  }
}

function download(blob, filename) {
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = filename;
  a.click();
  setTimeout(() => URL.revokeObjectURL(a.href), 5000);
}

render();
</script>
</body>
</html>
