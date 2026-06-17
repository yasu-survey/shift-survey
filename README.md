[index.html](https://github.com/user-attachments/files/29034636/index.html)
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>雇用契約アンケート</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Hiragino Sans', 'Meiryo', sans-serif; background: #f5f5f5; color: #333; }

  .header { background: #2c3e50; color: white; padding: 20px; text-align: center; }
  .header h1 { font-size: 1.3rem; margin-bottom: 4px; }
  .header p { font-size: 0.8rem; opacity: 0.8; }

  .notice { background: #fff8e1; border: 1.5px solid #f39c12; border-radius: 10px; padding: 16px; margin: 16px; font-size: 0.88rem; line-height: 1.6; color: #5a4400; }
  .notice b { color: #c0392b; }

  .section { padding: 0 20px 20px; max-width: 600px; margin: 0 auto; }

  .card { background: white; border-radius: 10px; padding: 20px; margin-bottom: 16px; box-shadow: 0 1px 4px rgba(0,0,0,0.08); }
  .card h3 { font-size: 0.85rem; color: #888; margin-bottom: 12px; text-transform: uppercase; letter-spacing: 0.5px; }

  label { display: block; font-size: 0.95rem; margin-bottom: 6px; font-weight: 500; }
  input[type="text"], input[type="number"], select, textarea {
    width: 100%; padding: 12px; border: 1.5px solid #ddd; border-radius: 8px;
    font-size: 1rem; font-family: inherit; -webkit-appearance: none; appearance: none;
  }
  input:focus, select:focus, textarea:focus { outline: none; border-color: #2c3e50; }
  textarea { resize: vertical; min-height: 70px; }

  .day-grid { display: grid; grid-template-columns: auto 1fr 1fr 1fr; gap: 8px; align-items: center; }
  .day-label { font-weight: 500; font-size: 0.95rem; padding: 8px 0; }
  .day-option label {
    display: flex; align-items: center; justify-content: center;
    width: 100%; padding: 10px 4px; border-radius: 8px;
    background: #f5f5f5; cursor: pointer; font-size: 1rem;
    border: 1.5px solid transparent; transition: all 0.2s;
  }
  .day-header { display: grid; grid-template-columns: auto 1fr 1fr 1fr; gap: 8px; margin-bottom: 4px; }
  .day-header span { text-align: center; font-size: 0.78rem; color: #888; }

  .btn { width: 100%; padding: 15px; border: none; border-radius: 10px; font-size: 1rem; font-weight: bold; cursor: pointer; }
  .btn-primary { background: #2c3e50; color: white; }
  .btn-primary:disabled { background: #95a5a6; }

  .legend { display: flex; gap: 12px; margin-bottom: 10px; flex-wrap: wrap; }
  .legend span { font-size: 0.8rem; }

  select { background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%23888' stroke-width='1.5' fill='none'/%3E%3C/svg%3E"); background-repeat: no-repeat; background-position: right 12px center; padding-right: 36px; background-color:white; }

  .complete-screen { display:none; text-align:center; padding: 60px 20px; }
  .complete-screen .icon { font-size: 3.5rem; margin-bottom: 16px; }
  .complete-screen h2 { font-size: 1.2rem; margin-bottom: 8px; }
  .complete-screen p { color: #666; font-size: 0.9rem; }

  .error-msg { color: #e74c3c; font-size: 0.85rem; margin-top: 6px; display: none; }
</style>
</head>
<body>

<div id="formScreen">
  <div class="header">
    <h1>📋 雇用契約アンケート</h1>
    <p>マネケン JR三ノ宮駅店</p>
  </div>

  <div class="notice">
    <b>【目的】</b>8月以降の雇用契約の時間数確定のためのヒアリングです。入れる時間数を教えてください。<br>
    <b>期限は20日までに必ず登録お願いします。</b>不明な点などは森脇までご質問下さい。ご協力よろしくお願いします。
  </div>

  <div class="section">
    <div class="card">
      <h3>基本情報</h3>
      <div>
        <label>名前</label>
        <input type="text" id="name" placeholder="例：田中 花子">
      </div>
    </div>

    <div class="card">
      <h3>希望条件</h3>
      <div style="margin-bottom:14px;">
        <label>週の希望勤務日数</label>
        <select id="daysPerWeek">
          <option value="">選択してください</option>
          <option value="1">週1日</option>
          <option value="2">週2日</option>
          <option value="3">週3日</option>
          <option value="4">週4日</option>
          <option value="5">週5日</option>
        </select>
      </div>
      <div>
        <label>月収希望（万円）</label>
        <input type="number" id="monthlyWage" placeholder="例：8" min="1" max="50" step="0.5">
        <div style="font-size:0.78rem;color:#888;margin-top:6px;line-height:1.5;">
          ※概算で構いません。金額より時間数で考えたい方は、下の「備考」欄にその旨と希望時間数（例：1日5時間希望）をご記入ください。
        </div>
      </div>
    </div>


    <div class="card">
      <h3>曜日の入れる・入れない</h3>
      <div class="legend">
        <span>🟢 ◯ 入れる</span>
        <span>🔴 ✕ 入れない</span>
        <span>🟡 △ できれば</span>
      </div>
      <div class="day-header"><span></span><span>◯</span><span>✕</span><span>△</span></div>
      <div class="day-grid" id="dayGrid"></div>
      <div class="error-msg" id="dayError">曜日をすべて選択してください</div>
    </div>

    <div class="card">
      <h3>備考</h3>
      <textarea id="note" placeholder="ご自由にご記入ください（例：シフトの希望時間帯など）"></textarea>
    </div>

    <button class="btn btn-primary" id="submitBtn" onclick="submitForm()">登録する</button>
  </div>
</div>

<div class="complete-screen" id="completeScreen">
  <div class="icon">✅</div>
  <h2>登録ありがとうございました</h2>
  <p>ご協力いただきありがとうございます。<br>不明な点は森脇までご連絡ください。</p>
</div>

<script>
const GAS_URL = "https://script.google.com/macros/s/AKfycbxWLSydpg0R3MmK9v7Ba7waf6cpRotd7YNAsCc5T_CoVgk89BRf5c5g4t7Y9W9C7s_0/exec";

const days = ['月','火','水','木','金','土','日'];
const dayValues = {};
days.forEach(d => dayValues[d] = '');

function buildDayGrid() {
  const grid = document.getElementById('dayGrid');
  grid.innerHTML = '';
  days.forEach(d => {
    const label = document.createElement('div');
    label.className = 'day-label';
    label.textContent = d;
    grid.appendChild(label);

    const configs = [
      { val: '◯', bg: '#e8f8e8', color: '#27ae60' },
      { val: '✕', bg: '#fde8e8', color: '#e74c3c' },
      { val: '△', bg: '#fff8e1', color: '#f39c12' },
    ];

    configs.forEach((cfg, i) => {
      const wrap = document.createElement('div');
      wrap.className = 'day-option';
      const btn = document.createElement('label');
      btn.textContent = cfg.val;
      btn.id = `day_${d}_${i}`;

      btn.onclick = function() {
        configs.forEach((_, j) => {
          const other = document.getElementById(`day_${d}_${j}`);
          other.style.background = '#f5f5f5';
          other.style.borderColor = 'transparent';
          other.style.color = '#333';
          other.style.fontWeight = 'normal';
        });
        btn.style.background = cfg.bg;
        btn.style.borderColor = cfg.color;
        btn.style.color = cfg.color;
        btn.style.fontWeight = 'bold';
        dayValues[d] = cfg.val;
        document.getElementById('dayError').style.display = 'none';
      };

      wrap.appendChild(btn);
      grid.appendChild(wrap);
    });
  });
}

function submitForm() {
  const name = document.getElementById('name').value.trim();
  const daysPerWeek = document.getElementById('daysPerWeek').value;
  const monthlyWage = document.getElementById('monthlyWage').value;
  const note = document.getElementById('note').value.trim();

  if(!name) { alert('名前を入力してください。'); return; }
  if(!daysPerWeek) { alert('週の希望勤務日数を選択してください。'); return; }
  if(!monthlyWage) { alert('月収希望を入力してください。'); return; }

  const unAnswered = days.filter(d => !dayValues[d]);
  if(unAnswered.length > 0) {
    document.getElementById('dayError').style.display = 'block';
    document.getElementById('dayError').textContent = `曜日が未選択です：${unAnswered.join('、')}`;
    return;
  }

  const payload = {
    name: name,
    daysPerWeek: daysPerWeek,
    monthlyWage: monthlyWage,
    mon: dayValues['月'],
    tue: dayValues['火'],
    wed: dayValues['水'],
    thu: dayValues['木'],
    fri: dayValues['金'],
    sat: dayValues['土'],
    sun: dayValues['日'],
    note: note
  };

  const btn = document.getElementById('submitBtn');
  btn.disabled = true;
  btn.textContent = '送信中...';

  fetch(GAS_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'text/plain' },
    body: JSON.stringify(payload)
  })
  .then(() => {
    document.getElementById('formScreen').style.display = 'none';
    document.getElementById('completeScreen').style.display = 'block';
  })
  .catch(() => {
    alert('送信に失敗しました。通信環境をご確認の上、再度お試しください。');
    btn.disabled = false;
    btn.textContent = '登録する';
  });
}

buildDayGrid();
</script>
</body>
</html>
