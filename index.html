<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Günlük Takip — Su & Sigara</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --water: #38bdf8;
      --smoke: #fb7185;
      --accent: #334155;
      --ok: #4ade80;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      padding: 24px 16px;
    }

    .container {
      width: 100%;
      max-width: 720px;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    header h1 { font-size: 1.5rem; font-weight: 700; }

    .date-picker {
      background: var(--card);
      border: 1px solid var(--accent);
      color: var(--text);
      padding: 8px 12px;
      border-radius: 10px;
      font-size: 0.95rem;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 16px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--accent);
      border-radius: 16px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .badge {
      font-size: 0.8rem;
      padding: 4px 10px;
      border-radius: 999px;
      background: var(--accent);
      color: var(--muted);
    }

    .count {
      font-size: 3rem;
      font-weight: 800;
      text-align: center;
      letter-spacing: -1px;
    }

    .water .count { color: var(--water); }
    .smoke .count { color: var(--smoke); }

    .progress-bg {
      height: 10px;
      background: #0f172a;
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      border-radius: 999px;
      transition: width 0.25s ease;
    }

    .water .progress-fill { background: var(--water); }
    .smoke .progress-fill { background: var(--smoke); }

    .controls {
      display: flex;
      gap: 10px;
      justify-content: center;
    }

    button {
      cursor: pointer;
      border: none;
      border-radius: 12px;
      padding: 12px 20px;
      font-size: 1rem;
      font-weight: 600;
      color: var(--text);
      background: var(--accent);
      transition: transform 0.1s ease, opacity 0.2s ease;
      flex: 1;
    }

    button:active { transform: scale(0.96); }
    button:hover { opacity: 0.9; }

    .btn-water { background: #0284c7; }
    .btn-smoke { background: #e11d48; }

    .goals {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.85rem;
      color: var(--muted);
    }

    .goals input {
      width: 56px;
      background: var(--bg);
      border: 1px solid var(--accent);
      color: var(--text);
      border-radius: 6px;
      padding: 4px 6px;
      text-align: center;
    }

    .history-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-height: 260px;
      overflow-y: auto;
    }

    .history-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: var(--bg);
      padding: 10px 14px;
      border-radius: 10px;
      font-size: 0.92rem;
    }

    .history-stats {
      display: flex;
      gap: 16px;
      font-weight: 600;
    }

    .stat-water { color: var(--water); }
    .stat-smoke { color: var(--smoke); }

    .footer-note {
      text-align: center;
      font-size: 0.8rem;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Günlük Alışkanlık Takibi</h1>
      <input type="date" id="datePicker" class="date-picker" />
    </header>

    <div class="grid">
      <!-- Su Kartı -->
      <div class="card water">
        <div class="card-header">
          <h2>💧 Su</h2>
          <span class="badge" id="waterStatus">0 / 8 bardak</span>
        </div>
        <div class="count" id="waterCount">0</div>
        <div class="progress-bg">
          <div class="progress-fill" id="waterBar"></div>
        </div>
        <div class="controls">
          <button onclick="changeVal('water', -1)">− 1</button>
          <button class="btn-water" onclick="changeVal('water', 1)">+ 1 Bardak</button>
        </div>
        <div class="goals">
          <span>Günlük hedef:</span>
          <input type="number" id="waterGoal" min="1" max="30" value="8" onchange="saveGoals()" />
        </div>
      </div>

      <!-- Sigara Kartı -->
      <div class="card smoke">
        <div class="card-header">
          <h2>🚬 Sigara</h2>
          <span class="badge" id="smokeStatus">0 / 10 adet</span>
        </div>
        <div class="count" id="smokeCount">0</div>
        <div class="progress-bg">
          <div class="progress-fill" id="smokeBar"></div>
        </div>
        <div class="controls">
          <button onclick="changeVal('smoke', -1)">− 1</button>
          <button class="btn-smoke" onclick="changeVal('smoke', 1)">+ 1 Adet</button>
        </div>
        <div class="goals">
          <span>Günlük sınır:</span>
          <input type="number" id="smokeGoal" min="0" max="100" value="10" onchange="saveGoals()" />
        </div>
      </div>
    </div>

    <!-- Geçmiş -->
    <div class="card">
      <div class="card-header">
        <h2>Son Kayıtlar</h2>
        <button style="flex:0; padding:6px 12px; font-size:0.8rem;" onclick="resetDay()">Günü Sıfırla</button>
      </div>
      <div class="history-list" id="historyList"></div>
    </div>

    <p class="footer-note">Veriler tarayıcında (localStorage) otomatik kaydedilir.</p>
  </div>

  <script>
    const STORAGE_KEY = 'daily_tracker_data_v1';
    const GOAL_KEY = 'daily_tracker_goals_v1';

    const datePicker = document.getElementById('datePicker');
    const waterGoalInput = document.getElementById('waterGoal');
    const smokeGoalInput = document.getElementById('smokeGoal');

    function getToday() {
      const d = new Date();
      return d.toISOString().split('T')[0];
    }

    function loadData() {
      return JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');
    }

    function saveData(data) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
    }

    function loadGoals() {
      const g = JSON.parse(localStorage.getItem(GOAL_KEY) || '{"water":8,"smoke":10}');
      waterGoalInput.value = g.water;
      smokeGoalInput.value = g.smoke;
      return g;
    }

    function saveGoals() {
      const goals = {
        water: Math.max(1, parseInt(waterGoalInput.value) || 8),
        smoke: Math.max(0, parseInt(smokeGoalInput.value) || 0)
      };
      localStorage.setItem(GOAL_KEY, JSON.stringify(goals));
      render();
    }

    function changeVal(type, delta) {
      const date = datePicker.value;
      const data = loadData();
      if (!data[date]) data[date] = { water: 0, smoke: 0 };
      data[date][type] = Math.max(0, data[date][type] + delta);
      saveData(data);
      render();
    }

    function resetDay() {
      const date = datePicker.value;
      const data = loadData();
      if (data[date]) {
        data[date] = { water: 0, smoke: 0 };
        saveData(data);
        render();
      }
    }

    function render() {
      const date = datePicker.value;
      const data = loadData();
      const goals = {
        water: Math.max(1, parseInt(waterGoalInput.value) || 8),
        smoke: Math.max(0, parseInt(smokeGoalInput.value) || 0)
      };
      const entry = data[date] || { water: 0, smoke: 0 };

      document.getElementById('waterCount').textContent = entry.water;
      document.getElementById('smokeCount').textContent = entry.smoke;

      document.getElementById('waterStatus').textContent = `${entry.water} / ${goals.water} bardak`;
      document.getElementById('smokeStatus').textContent = `${entry.smoke} / ${goals.smoke} adet`;

      const waterPct = Math.min(100, (entry.water / goals.water) * 100);
      const smokePct = goals.smoke > 0 ? Math.min(100, (entry.smoke / goals.smoke) * 100) : (entry.smoke > 0 ? 100 : 0);

      document.getElementById('waterBar').style.width = `${waterPct}%`;
      document.getElementById('smokeBar').style.width = `${smokePct}%`;

      const historyList = document.getElementById('historyList');
      const dates = Object.keys(data).sort().reverse().slice(0, 14);
      if (dates.length === 0) {
        historyList.innerHTML = '<div style="color:#94a3b8; font-size:0.9rem;">Henüz kayıt yok.</div>';
        return;
      }

      historyList.innerHTML = dates.map(d => `
        <div class="history-item">
          <span>${d}</span>
          <div class="history-stats">
            <span class="stat-water">💧 ${data[d].water}</span>
            <span class="stat-smoke">🚬 ${data[d].smoke}</span>
          </div>
        </div>
      `).join('');
    }

    datePicker.value = getToday();
    datePicker.addEventListener('change', render);
    loadGoals();
    render();
  </script>
</body>
</html>
