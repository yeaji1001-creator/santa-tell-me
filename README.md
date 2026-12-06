# santa-tell-me
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pop Song English | Santa Tell Me - Ariana Grande</title>
  <style>
    :root {
      --primary: #c0392b;
      --primary-dark: #96281b;
      --secondary: #1e8449;
      --bg: #fdfbf7;
      --card-bg: #ffffff;
      --text: #2c3e50;
      --muted: #7f8c8d;
      --border: #e5e7eb;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding-bottom: 60px;
    }

    header {
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));
      color: white;
      text-align: center;
      padding: 2.2rem 1rem;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }

    header h1 {
      font-size: 1.8rem;
      margin-bottom: 0.4rem;
    }

    header p {
      font-size: 0.95rem;
      opacity: 0.9;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
      padding: 1.5rem 1rem;
    }

    /* YouTube Video Section */
    .video-wrapper {
      background: var(--card-bg);
      border-radius: 12px;
      padding: 1rem;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
      margin-bottom: 1.5rem;
      border: 1px solid var(--border);
    }

    .video-container {
      position: relative;
      padding-bottom: 56.25%;
      height: 0;
      overflow: hidden;
      border-radius: 8px;
      background: #000;
    }

    .video-container iframe {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
    }

    /* Navigation Tabs */
    .tabs {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 0.5rem;
      margin-bottom: 1.5rem;
    }

    .tab-btn {
      background: var(--card-bg);
      border: 2px solid var(--border);
      padding: 0.85rem 0.5rem;
      border-radius: 10px;
      font-weight: 700;
      font-size: 0.95rem;
      color: var(--text);
      cursor: pointer;
      transition: all 0.2s;
    }

    .tab-btn:hover {
      border-color: var(--primary);
    }

    .tab-btn.active {
      background: var(--primary);
      color: white;
      border-color: var(--primary);
    }

    .tab-content {
      display: none;
      background: var(--card-bg);
      padding: 1.8rem;
      border-radius: 12px;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
      border: 1px solid var(--border);
    }

    .tab-content.active {
      display: block;
    }

    h2.section-title {
      font-size: 1.35rem;
      color: var(--primary-dark);
      margin-bottom: 0.5rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    p.section-desc {
      color: var(--muted);
      font-size: 0.92rem;
      margin-bottom: 1.5rem;
    }

    /* Word Bank */
    .word-bank {
      background: #f8f9fa;
      border: 1px dashed #cbd5e1;
      padding: 1rem;
      border-radius: 8px;
      margin-bottom: 1.5rem;
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .word-chip {
      background: white;
      border: 1px solid #cbd5e1;
      padding: 0.3rem 0.7rem;
      border-radius: 20px;
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--text);
    }

    /* Lyrics Fill in the blank */
    .lyrics-box {
      font-size: 1.05rem;
      line-height: 2.2;
      background: #fafafa;
      padding: 1.5rem;
      border-radius: 10px;
      border: 1px solid var(--border);
    }

    .stanza {
      margin-bottom: 1.3rem;
    }

    .blank-input {
      border: none;
      border-bottom: 2px solid var(--primary);
      background: #fff5f5;
      padding: 0.15rem 0.4rem;
      font-size: 1rem;
      font-weight: 600;
      color: var(--primary-dark);
      width: 210px;
      text-align: center;
      border-radius: 4px 4px 0 0;
      transition: all 0.2s;
    }

    .blank-input:focus {
      outline: none;
      background: #ffe3e3;
    }

    .blank-input.correct {
      border-bottom-color: var(--secondary);
      background: #e8f8f5;
      color: var(--secondary);
    }

    .blank-input.incorrect {
      border-bottom-color: #e74c3c;
      background: #fadbd8;
      color: #c0392b;
    }

    /* Buttons */
    .btn-group {
      margin-top: 1.5rem;
      display: flex;
      gap: 0.8rem;
      flex-wrap: wrap;
    }

    .btn {
      padding: 0.75rem 1.4rem;
      border: none;
      border-radius: 8px;
      font-weight: 700;
      font-size: 0.95rem;
      cursor: pointer;
      transition: opacity 0.2s;
    }

    .btn:hover {
      opacity: 0.9;
    }

    .btn-primary {
      background: var(--primary);
      color: white;
    }

    .btn-secondary {
      background: var(--secondary);
      color: white;
    }

    .btn-outline {
      background: white;
      border: 1.5px solid var(--border);
      color: var(--text);
    }

    .score-banner {
      margin-top: 1rem;
      padding: 1rem;
      border-radius: 8px;
      font-weight: 700;
      display: none;
    }

    /* Study Cards (Tab 2) */
    .card-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 1rem;
    }

    .study-card {
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.2rem;
      background: #fff;
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .study-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 6px 15px rgba(0, 0, 0, 0.06);
    }

    .badge {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 700;
      padding: 0.2rem 0.55rem;
      border-radius: 6px;
      background: #fdecea;
      color: var(--primary);
      margin-bottom: 0.5rem;
    }

    .expr-title {
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--text);
      margin-bottom: 0.3rem;
    }

    .expr-meaning {
      font-weight: 700;
      color: var(--secondary);
      margin-bottom: 0.5rem;
      font-size: 0.98rem;
    }

    .expr-nuance {
      font-size: 0.88rem;
      color: #555;
      background: #f8f9fa;
      padding: 0.6rem;
      border-radius: 6px;
    }

    /* Writing Practice (Tab 3) */
    .writing-item {
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.3rem;
      margin-bottom: 1.2rem;
      background: #fcfcfc;
    }

    .example-box {
      background: #eef6f2;
      padding: 0.8rem 1rem;
      border-radius: 8px;
      margin-bottom: 1rem;
      font-size: 0.93rem;
    }

    .prompt-ko {
      font-weight: 700;
      margin-bottom: 0.5rem;
      color: var(--text);
    }

    .writing-input-row {
      display: flex;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .writing-input {
      flex: 1;
      min-width: 240px;
      padding: 0.65rem 0.9rem;
      border: 1.5px solid #cbd5e1;
      border-radius: 8px;
      font-size: 0.95rem;
    }

    .answer-reveal {
      margin-top: 0.7rem;
      padding: 0.7rem 1rem;
      background: #fff8e7;
      border-left: 4px solid #f39c12;
      border-radius: 4px;
      font-size: 0.93rem;
      display: none;
    }

    /* Summary Table (Tab 4) */
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 0.5rem;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 0.85rem;
      text-align: left;
      font-size: 0.93rem;
    }

    th {
      background: #f8f9fa;
      font-weight: 700;
      color: var(--primary-dark);
    }

    tr:nth-child(even) {
      background: #fcfcfc;
    }

    @media (max-width: 640px) {
      .tabs {
        grid-template-columns: repeat(2, 1fr);
      }
      .blank-input {
        width: 165px;
      }
    }
  </style>
</head>
<body>

<header>
  <h1>🎄 Pop Song English: Santa Tell Me</h1>
  <p>Ariana Grande | 원어민 필수 구동사 · 숙어 · 관용 표현 마스터하기</p>
</header>

<div class="container">
  <!-- YouTube Player -->
  <div class="video-wrapper">
    <div class="video-container">
      <iframe
        src="https://www.youtube.com/embed/nlR0MkrRklg"
        title="Ariana Grande - Santa Tell Me"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowfullscreen>
      </iframe>
    </div>
  </div>

  <!-- Navigation Tabs -->
  <div class="tabs">
    <button class="tab-btn active" onclick="openTab('tab1', this)">1. 노래 듣고 빈칸 채우기</button>
    <button class="tab-btn" onclick="openTab('tab2', this)">2. 핵심 표현 의미 공부</button>
    <button class="tab-btn" onclick="openTab('tab3', this)">3. 실전 영작 연습</button>
    <button class="tab-btn" onclick="openTab('tab4', this)">4. 한눈에 뜻 정리</button>
  </div>

  <!-- TAB 1: Listening & Fill-in-the-blanks -->
  <div id="tab1" class="tab-content active">
    <h2 class="section-title">🎧 1. 노래 듣고 빈칸 채우기 (Listening Activity)</h2>
    <p class="section-desc">노래를 들으며 아래 보기(Word Bank)의 표현을 알맞은 빈칸에 입력하세요. (대소문자 무관)</p>

    <div class="word-bank" id="wordBank"></div>

    <div class="lyrics-box">
      <div class="stanza">
        Santa, tell me if you're really there<br>
        Don't make me (1) <input type="text" class="blank-input" data-ans="fall in love" placeholder="빈칸 1"> again<br>
        If he won't be here next year<br>
        Santa, tell me if he really cares<br>
        'Cause I can't (2) <input type="text" class="blank-input" data-ans="give it all away" placeholder="빈칸 2"><br>
        If he won't be here next year
      </div>

      <div class="stanza">
        Feeling Christmas all around<br>
        And I'm trying to (3) <input type="text" class="blank-input" data-ans="play it cool" placeholder="빈칸 3"><br>
        But it's hard to focus when I see him walkin' 'cross the room<br>
        "Let it Snow" is (4) <input type="text" class="blank-input" data-ans="blasting out" placeholder="빈칸 4"><br>
        But I won't (5) <input type="text" class="blank-input" data-ans="get in the mood" placeholder="빈칸 5"><br>
        I'm avoiding every mistletoe until I know<br>
        It's true love that he thinks of<br>
        So next Christmas, I'm not all alone, boy
      </div>

      <div class="stanza">
        (6) <input type="text" class="blank-input" data-ans="I've been down this road before" placeholder="빈칸 6" style="width: 260px;"><br>
        Fell in love on Christmas night (ooh, babe)<br>
        But on New Year's Day, I woke up and he wasn't (7) <input type="text" class="blank-input" data-ans="by my side" placeholder="빈칸 7"><br>
        Now I need someone to hold, be my fire in the cold<br>
        But it's (8) <input type="text" class="blank-input" data-ans="hard to tell" placeholder="빈칸 8"> if this is (9) <input type="text" class="blank-input" data-ans="just a fling" placeholder="빈칸 9"><br>
        Or if it's true love that he thinks of<br>
        So next Christmas, I'm not all alone, babe
      </div>

      <div class="stanza">
        Oh, I wanna have him beside me like oh-oh-oh<br>
        On the 25th by that fire place, oh-oh-oh<br>
        But I don't want a new (10) <input type="text" class="blank-input" data-ans="broken heart" placeholder="빈칸 10"><br>
        This year I've got to be smart
      </div>
    </div>

    <div class="btn-group">
      <button class="btn btn-primary" onclick="checkBlanks()">채점하기</button>
      <button class="btn btn-secondary" onclick="showBlankAnswers()">정답 보기</button>
      <button class="btn btn-outline" onclick="resetBlanks()">다시 풀기</button>
    </div>
    <div id="scoreBanner" class="score-banner"></div>
  </div>

  <!-- TAB 2: Meaning & Nuance -->
  <div id="tab2" class="tab-content">
    <h2 class="section-title">💡 2. 핵심 표현 의미 및 뉘앙스 공부하기</h2>
    <p class="section-desc">원어민들이 일상 대화에서 자주 쓰는 구동사와 관용 표현의 속뜻을 익혀봅시다.</p>
    <div class="card-grid" id="studyCards"></div>
  </div>

  <!-- TAB 3: Writing Practice -->
  <div id="tab3" class="tab-content">
    <h2 class="section-title">✍️ 3. 실제로 영작해보기 (Writing Practice)</h2>
    <p class="section-desc">예문을 참고하여 주어진 한국어 문장을 영작해 본 뒤, 모범 답안과 비교해 보세요.</p>
    <div id="writingList"></div>
  </div>

  <!-- TAB 4: Summary Table -->
  <div id="tab4" class="tab-content">
    <h2 class="section-title">📋 4. 핵심 표현 뜻 총정리</h2>
    <p class="section-desc">학습한 10가지 핵심 표현을 한눈에 복습하고 시험 대비용으로 정리하세요.</p>
    <table>
      <thead>
        <tr>
          <th style="width: 60px;">번호</th>
          <th style="width: 240px;">표현 (원형 기준)</th>
          <th style="width: 110px;">유형</th>
          <th>핵심 의미</th>
        </tr>
      </thead>
      <tbody id="summaryTableBody"></tbody>
    </table>
  </div>
</div>

<script>
  const expressions = [
    {
      id: 1,
      lyricForm: "fall in love",
      baseForm: "fall in love (with ~)",
      type: "숙어",
      meaning: "(~와) 사랑에 빠지다",
      nuance: "의도치 않게 감정에 '푹 빠지다(fall)'라는 뉘앙스로, 단순한 호감(like)보다 깊은 감정을 나타냅니다.",
      exampleEn: "It is easy to fall in love with the cozy atmosphere of this cafe.",
      exampleKo: "이 카페의 아늑한 분위기와 사랑에 빠지기는 쉽다.",
      promptKo: "그녀는 여행 중에 그 도시와 사랑에 빠졌다.",
      answerEn: "She fell in love with the city during her trip."
    },
    {
      id: 2,
      lyricForm: "give it all away",
      baseForm: "give it all away",
      type: "구동사",
      meaning: "(마음·열정을) 전부 내주다, 아낌없이 다 주다",
      nuance: "원래 물건이나 비밀을 남에게 넘겨주다(give away)에서 확장되어 '내 진심과 사랑을 남김없이 다 바치다'라는 뜻입니다.",
      exampleEn: "Don't give it all away on the first date; keep some mystery!",
      exampleKo: "첫 데이트에서 네 진심을 전부 다 보여주지 마; 신비감을 좀 남겨둬!",
      promptKo: "나는 다시 상처받을까 봐 내 마음을 전부 다 줄 수가 없어.",
      answerEn: "I can't give it all away because I'm afraid of getting hurt again."
    },
    {
      id: 3,
      lyricForm: "play it cool",
      baseForm: "play it cool",
      type: "관용표현",
      meaning: "쿨한 척하다, 태연한 척하다, 감정을 숨기다",
      nuance: "속으로는 긴장되거나 설레지만 겉으로는 아무렇지 않은 듯 침착하게 행동할 때 쓰는 매우 흔한 구어체입니다.",
      exampleEn: "When you see your crush walking by, just smile and play it cool.",
      exampleKo: "짝사랑하는 사람이 지나가는 걸 보면, 그냥 미소 짓고 태연한 척해.",
      promptKo: "그는 시험 결과 때문에 긴장했지만 쿨한 척하려고 노력했다.",
      answerEn: "He was nervous about the exam results, but he tried to play it cool."
    },
    {
      id: 4,
      lyricForm: "blasting out",
      baseForm: "blast out",
      type: "구동사",
      meaning: "(음악·소리가) 쾅쾅 크게 울려 퍼지다",
      nuance: "폭발하다(blast)에서 유래해 스피커나 라디오에서 음악 소리가 아주 크게 터져 나오는 생동감 있는 표현입니다.",
      exampleEn: "My neighbor always has loud rock music blasting out of his room.",
      exampleKo: "내 이웃집에서는 항상 시끄러운 록 음악이 방 밖으로 쾅쾅 울려 퍼진다.",
      promptKo: "학교 종이 울리자마자 신나는 음악이 스피커에서 크게 흘러나왔다.",
      answerEn: "Exciting music blasted out of the speakers as soon as the school bell rang."
    },
    {
      id: 5,
      lyricForm: "get in the mood",
      baseForm: "get in the mood (for ~)",
      type: "숙어",
      meaning: "(~할) 기분이 나다, 분위기에 젖다",
      nuance: "특정 활동이나 축제, 공부를 즐길 심리적 준비(mood) 상태에 들어간다는 의미입니다.",
      exampleEn: "Listening to carols helps me get in the mood for winter holidays.",
      exampleKo: "캐럴을 듣는 것은 내가 겨울 연휴 분위기를 내는 데 도움이 된다.",
      promptKo: "나는 너무 피곤해서 파티를 즐길 기분이 안 나.",
      answerEn: "I'm too tired to get in the mood for a party."
    },
    {
      id: 6,
      lyricForm: "I've been down this road before",
      baseForm: "be down this road before",
      type: "관용표현",
      meaning: "예전에도 이런 일을 겪어봤다 (익숙한 상황이다)",
      nuance: "같은 길(road)을 이미 걸어봤다는 비유로, 과거의 실패나 비슷한 연애 패턴을 경험해 봐서 결과를 안다는 뜻입니다.",
      exampleEn: "Trust my advice—I've been down this road before, and it won't work.",
      exampleKo: "내 조언을 믿어—나도 예전에 이 일을 겪어봤는데, 그건 안 될 거야.",
      promptKo: "우리는 전에도 이런 상황을 겪어봤으니 이번엔 더 잘 대처할 수 있어.",
      answerEn: "We've been down this road before, so we can handle it better this time."
    },
    {
      id: 7,
      lyricForm: "by my side",
      baseForm: "by one's side",
      type: "숙어",
      meaning: "~의 곁에, ~의 편에",
      nuance: "단순히 물리적인 옆자리(next to)를 넘어 심리적으로 든든하게 지지하고 함께해 준다는 따뜻한 뉘앙스를 담고 있습니다.",
      exampleEn: "Thank you for always staying by my side during hard times.",
      exampleKo: "힘든 시기에 항상 내 곁을 지켜줘서 고마워.",
      promptKo: "진정한 친구는 네가 도움이 필요할 때 네 곁에 있어 주는 사람이다.",
      answerEn: "A true friend is someone who stays by your side when you need help."
    },
    {
      id: 8,
      lyricForm: "hard to tell",
      baseForm: "hard to tell",
      type: "관용표현",
      meaning: "구별하기 어렵다, 판단하기 힘들다",
      nuance: "여기서 tell은 '말하다'가 아니라 '구별하다/알아채다(distinguish)'라는 뜻으로 회화에서 정말 자주 쓰입니다.",
      exampleEn: "Since they are identical twins, it is really hard to tell who is who.",
      exampleKo: "그들은 일란성 쌍둥이라서 누가 누구인지 구별하기가 정말 어렵다.",
      promptKo: "그가 농담하는 건지 진심인지 판단하기 어렵다.",
      answerEn: "It is hard to tell if he is joking or being serious."
    },
    {
      id: 9,
      lyricForm: "just a fling",
      baseForm: "just a fling",
      type: "명사구/숙어",
      meaning: "잠깐의 불장난, 가벼운 만남",
      nuance: "진지한 연애(serious relationship)의 반대말로, 짧은 기간 가볍게 즐기는 일시적인 호감이나 관계를 뜻합니다.",
      exampleEn: "She thought it was true love, but to him, it was just a fling.",
      exampleKo: "그녀는 그것이 진정한 사랑이라고 생각했지만, 그에게는 그저 잠깐의 가벼운 만남일 뿐이었다.",
      promptKo: "진지하게 만날 게 아니라면 그냥 가벼운 만남으로 시작하지 마.",
      answerEn: "Don't start if it's just a fling and nothing serious."
    },
    {
      id: 10,
      lyricForm: "broken heart",
      baseForm: "a broken heart",
      type: "관용표현",
      meaning: "실연의 아픔, 상처받은 마음",
      nuance: "사랑이 끝나거나 거절당한 뒤 겪는 깊은 감정적 고통과 실연 자체를 가리키는 표현입니다.",
      exampleEn: "Time is the best medicine to heal a broken heart.",
      exampleKo: "시간은 실연의 아픔을 치유하는 최고의 약이다.",
      promptKo: "그는 첫사랑과 헤어진 후 실연의 아픔을 겪었다.",
      answerEn: "He suffered from a broken heart after breaking up with his first love."
    }
  ];

  // Render Word Bank (shuffled)
  const wordBankEl = document.getElementById('wordBank');
  const shuffled = [...expressions].sort(() => Math.random() - 0.5);
  shuffled.forEach(item => {
    const chip = document.createElement('span');
    chip.className = 'word-chip';
    chip.textContent = item.lyricForm;
    wordBankEl.appendChild(chip);
  });

  // Render Study Cards (Tab 2)
  const studyCardsEl = document.getElementById('studyCards');
  expressions.forEach(item => {
    const card = document.createElement('div');
    card.className = 'study-card';
    card.innerHTML = `
      <span class="badge">#${item.id} · ${item.type}</span>
      <div class="expr-title">${item.baseForm}</div>
      <div class="expr-meaning">${item.meaning}</div>
      <div class="expr-nuance">${item.nuance}</div>
    `;
    studyCardsEl.appendChild(card);
  });

  // Render Writing Practice (Tab 3)
  const writingListEl = document.getElementById('writingList');
  expressions.forEach(item => {
    const div = document.createElement('div');
    div.className = 'writing-item';
    div.innerHTML = `
      <span class="badge">#${item.id} · ${item.baseForm}</span>
      <div class="example-box">
        <strong>[예문]</strong> ${item.exampleEn}<br>
        <span style="color:#555;">(${item.exampleKo})</span>
      </div>
      <div class="prompt-ko">Q${item.id}. ${item.promptKo}</div>
      <div class="writing-input-row">
        <input type="text" class="writing-input" placeholder="여기에 영작해 보세요...">
        <button class="btn btn-primary" onclick="toggleAnswer(${item.id})">모범 답안 확인</button>
      </div>
      <div class="answer-reveal" id="ans-${item.id}">
        <strong>모범 답안:</strong> ${item.answerEn}
      </div>
    `;
    writingListEl.appendChild(div);
  });

  // Render Summary Table (Tab 4)
  const tableBodyEl = document.getElementById('summaryTableBody');
  expressions.forEach(item => {
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td><strong>${item.id}</strong></td>
      <td><strong>${item.baseForm}</strong></td>
      <td><span class="badge" style="margin:0;">${item.type}</span></td>
      <td>${item.meaning}</td>
    `;
    tableBodyEl.appendChild(tr);
  });

  // Tab Switching
  function openTab(tabId, btnEl) {
    document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));
    document.getElementById(tabId).classList.add('active');
    btnEl.classList.add('active');
  }

  // Normalize string for flexible grading
  function normalize(str) {
    return str.toLowerCase().replace(/[’']/g, "'").replace(/\s+/g, ' ').trim();
  }

  // Grade Blanks
  function checkBlanks() {
    const inputs = document.querySelectorAll('.blank-input');
    let score = 0;

    inputs.forEach(input => {
      const userAns = normalize(input.value);
      const correctAns = normalize(input.dataset.ans);
      input.classList.remove('correct', 'incorrect');

      if (userAns === correctAns) {
        input.classList.add('correct');
        score++;
      } else {
        input.classList.add('incorrect');
      }
    });

    const banner = document.getElementById('scoreBanner');
    banner.style.display = 'block';
    if (score === inputs.length) {
      banner.style.background = '#e8f8f5';
      banner.style.color = '#1e8449';
      banner.textContent = `🎉 완벽합니다! 10문제 중 ${score}문제를 모두 맞혔습니다!`;
    } else {
      banner.style.background = '#fdecea';
      banner.style.color = '#c0392b';
      banner.textContent = `채점 결과: 10문제 중 ${score}문제 정답! 빨간색 칸을 다시 확인해 보세요.`;
    }
  }

  // Show Answers
  function showBlankAnswers() {
    const inputs = document.querySelectorAll('.blank-input');
    inputs.forEach(input => {
      input.value = input.dataset.ans;
      input.classList.remove('incorrect');
      input.classList.add('correct');
    });
  }

  // Reset Blanks
  function resetBlanks() {
    const inputs = document.querySelectorAll('.blank-input');
    inputs.forEach(input => {
      input.value = '';
      input.classList.remove('correct', 'incorrect');
    });
    document.getElementById('scoreBanner').style.display = 'none';
  }

  // Toggle Writing Answer
  function toggleAnswer(id) {
    const el = document.getElementById(`ans-${id}`);
    el.style.display = el.style.display === 'block' ? 'none' : 'block';
  }
</script>

</body>
</html>