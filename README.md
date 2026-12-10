# Game-nirmana
Selamat belajar
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Petualangan Nirmana Dwimatra - Zaenal Abidin</title>
    <style>
        :root {
            --primary: #2c3e50;
            --accent: #e67e22;
            --bg: #ecf0f1;
            --card: #ffffff;
            --success: #27ae60;
            --danger: #c0392b;
        }
        * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body {
            background-color: var(--bg);
            color: var(--primary);
            margin: 0;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
            align-items: center;
            justify-content: center;
            padding: 15px;
        }
        .container {
            background: var(--card);
            width: 100%;
            max-width: 750px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            overflow: hidden;
            border: 3px solid var(--primary);
        }
        header {
            background: var(--primary);
            color: white;
            padding: 15px 20px;
            text-align: center;
        }
        header h1 { margin: 0; font-size: 1.5rem; letter-spacing: 1px; }
        header p { margin: 5px 0 0; font-size: 0.85rem; opacity: 0.9; }
        
        .screen { display: none; padding: 25px; }
        .screen.active { display: block; animation: fadeIn 0.4s; }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Form Login */
        .form-group { margin-bottom: 15px; }
        label { display: block; font-weight: bold; margin-bottom: 5px; }
        input[type="text"], select {
            width: 100%;
            padding: 12px;
            border: 2px solid #bdc3c7;
            border-radius: 8px;
            font-size: 1rem;
        }
        input:focus { border-color: var(--accent); outline: none; }

        /* Buttons */
        .btn {
            background: var(--accent);
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 1rem;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            width: 100%;
            transition: 0.2s;
        }
        .btn:hover { background: #d35400; transform: scale(1.01); }
        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
            margin-top: 10px;
        }
        .btn-outline:hover { background: var(--primary); color: white; }

        /* HUD Game */
        .hud {
            display: flex;
            justify-content: space-between;
            background: #f8f9fa;
            padding: 10px 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            border: 1px solid #dee2e6;
            font-weight: bold;
            font-size: 0.9rem;
        }

        /* Story & Visual Canvas */
        .story-box {
            background: #fff8e7;
            border-left: 5px solid var(--accent);
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 0 8px 8px 0;
            line-height: 1.5;
        }
        .visual-stage {
            background: #222;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 180px;
        }
        svg { width: 100%; max-width: 300px; height: 150px; background: white; border-radius: 6px; }

        /* Options */
        .options-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 10px;
        }
        .option-btn {
            background: #f1f2f6;
            border: 2px solid #ced6e0;
            padding: 12px 15px;
            border-radius: 8px;
            text-align: left;
            font-size: 0.95rem;
            cursor: pointer;
            transition: 0.2s;
            font-weight: 500;
        }
        .option-btn:hover { border-color: var(--accent); background: #fff3e0; }

        /* Feedback Modal */
        .feedback {
            margin-top: 15px;
            padding: 12px;
            border-radius: 8px;
            font-weight: bold;
            display: none;
        }
        .feedback.correct { background: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
        .feedback.wrong { background: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }

        /* Sertifikat Akhir */
        .certificate {
            border: 4px double var(--primary);
            padding: 25px;
            text-align: center;
            background: #fffdf9;
            border-radius: 10px;
        }
        .certificate h2 { color: var(--accent); margin-top: 0; }
        .player-highlight { font-size: 1.4rem; font-weight: bold; color: var(--primary); text-decoration: underline; margin: 10px 0; }

        footer {
            margin-top: 20px;
            text-align: center;
            font-size: 0.85rem;
            color: #555;
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>🎨 PETUALANGAN NIRMANA DWIMATRA</h1>
        <p>Eksplorasi Elemen & Prinsip Desain Dua Dimensi</p>
    </header>

    <!-- SCREEN 1: LOGIN AKSES -->
    <div id="screen-login" class="screen active">
        <div class="story-box">
            <strong>Selamat Datang, Penjelajah Rupa!</strong><br>
            Dunia Dwimatra telah kehilangan keseimbangan visualnya. Untuk memasuki gerbang dimensi dan memulihkan harmoni bentuk, silakan masukkan identitasmu terlebih dahulu.
        </div>
        <form id="login-form">
            <div class="form-group">
                <label for="playerName">Nama Lengkap Siswa:</label>
                <input type="text" id="playerName" placeholder="Contoh: Budi Santoso" required>
            </div>
            <div class="form-group">
                <label for="playerClass">Kelas:</label>
                <input type="text" id="playerClass" placeholder="Contoh: X-1 / XI Desain" required>
            </div>
            <button type="submit" class="btn">MULAI PETUALANGAN 🚀</button>
        </form>
    </div>

    <!-- SCREEN 2: GAMEPLAY -->
    <div id="screen-game" class="screen">
        <div class="hud">
            <span id="hud-player">👤 Pemain</span>
            <span id="hud-level">🗺️ Gerbang 1/5</span>
            <span id="hud-score">⭐ Skor: 0</span>
        </div>

        <div class="story-box" id="story-text">
            <!-- Narasi Cerita -->
        </div>

        <div class="visual-stage" id="visual-container">
            <!-- Ilustrasi SVG Nirmana -->
        </div>

        <p style="font-weight: bold; margin-bottom: 10px;" id="question-text">Pertanyaan...</p>

        <div class="options-grid" id="options-container">
            <!-- Tombol Pilihan Jawaban -->
        </div>

        <div id="feedback-box" class="feedback"></div>
        <button id="next-btn" class="btn" style="display: none; margin-top: 15px;">Lanjut ke Gerbang Berikutnya ➡️</button>
    </div>

    <!-- SCREEN 3: HASIL & SERTIFIKAT -->
    <div id="screen-end" class="screen">
        <div class="certificate">
            <h2>🏆 MISI SELESAI! 🏆</h2>
            <p>Diberikan kepada Penjelajah Rupa:</p>
            <div class="player-highlight" id="cert-name">Nama Siswa</div>
            <p id="cert-class" style="font-weight: bold; margin-top: -5px;">Kelas</p>
            <p>Telah berhasil menaklukkan seluruh tantangan di Dunia <strong>Nirmana Dwimatra</strong> dengan perolehan nilai akhir:</p>
            <h1 style="font-size: 2.5rem; color: var(--success); margin: 10px 0;" id="cert-score">100</h1>
            <p id="cert-rank" style="font-style: italic; color: #555;"></p>
            <hr style="margin: 20px 0; border: 0; border-top: 1px solid #ccc;">
            <p style="font-size: 0.85rem; margin: 0;">Disusun oleh: <strong>Zaenal Abidin</strong><br>SMAN 21 Surabaya</p>
        </div>
        <button onclick="location.reload()" class="btn btn-outline">Mainkan Ulang 🔄</button>
    </div>
</div>

<footer>
    Dikembangkan oleh <strong>Zaenal Abidin</strong> &bull; <strong>SMAN 21 Surabaya</strong>
</footer>

<script>
    // Data Level Petualangan Nirmana Dwimatra
    const levels = [
        {
            title: "Gerbang 1: Lembah Elemen Dasar",
            story: "Kamu tiba di Gerbang Pertama. Penjaga gerbang menghadangmu dengan sebuah kanvas kosong. Untuk membukanya, kamu harus memahami elemen paling fundamental dalam Nirmana Dwimatra (2 Dimensi).",
            svg: `<svg viewBox="0 0 200 100">
                    <circle cx="30" cy="50" r="3" fill="#2c3e50"/>
                    <line x1="60" y1="50" x2="120" y2="50" stroke="#e67e22" stroke-width="3"/>
                    <polygon points="145,25 185,25 165,75" fill="#2980b9"/>
                  </svg>`,
            question: "Perhatikan ilustrasi di atas (kiri ke kanan). Unsur rupa yang terbentuk dari deretan titik yang memanjang dan memiliki arah disebut...",
            options: [
                "A. Bidang (Shape)",
                "B. Garis (Line)",
                "C. Tekstur (Texture)",
                "D. Ruang (Space)"
            ],
            correct: 1,
            explanation: "Tepat! Titik yang ditarik memanjang akan membentuk Garis, dan garis yang saling bertemu ujungnya akan membentuk Bidang."
        },
        {
            title: "Gerbang 2: Jembatan Irama (Rhythm)",
            story: "Gerbang pertama terbuka! Di depanmu terbentang jurang yang hanya bisa diseberangi jika kamu menyusun batu pijakan dengan prinsip 'Irama' atau pengulangan gerak yang teratur.",
            svg: `<svg viewBox="0 0 200 100">
                    <rect x="15" y="60" width="20" height="20" fill="#2c3e50"/>
                    <rect x="45" y="45" width="20" height="35" fill="#e67e22"/>
                    <rect x="75" y="30" width="20" height="50" fill="#2c3e50"/>
                    <rect x="105" y="15" width="20" height="65" fill="#e67e22"/>
                    <rect x="135" y="30" width="20" height="50" fill="#2c3e50"/>
                    <rect x="165" y="45" width="20" height="35" fill="#e67e22"/>
                  </svg>`,
            question: "Susunan balok yang mengalami perubahan ukuran secara bertahap dan teratur seperti pada gambar disebut irama...",
            options: [
                "A. Repetisi (Pengulangan sama persis)",
                "B. Oposisi (Pertentangan ekstrem)",
                "C. Transisi / Gradasi (Perubahan bertahap)",
                "D. Anomali (Penyimpangan bentuk)"
            ],
            correct: 2,
            explanation: "Luar biasa! Perubahan ukuran secara bertahap (kecil ke besar lalu mengecil lagi) disebut irama Transisi atau Gradasi."
        },
        {
            title: "Gerbang 3: Kuil Keseimbangan (Balance)",
            story: "Kamu memasuki Kuil Keseimbangan. Di tengah ruangan terdapat timbangan raksasa yang miring. Kamu harus menyeimbangkan komposisi visual agar pintu kuil terbuka.",
            svg: `<svg viewBox="0 0 200 100">
                    <line x1="100" y1="10" x2="100" y2="90" stroke="#bdc3c7" stroke-dasharray="4"/>
                    <circle cx="50" cy="50" r="28" fill="#2c3e50"/>
                    <circle cx="140" cy="35" r="12" fill="#e67e22"/>
                    <circle cx="165" cy="55" r="10" fill="#e67e22"/>
                    <circle cx="145" cy="70" r="9" fill="#e67e22"/>
                  </svg>`,
            question: "Satu lingkaran besar di sisi kiri diimbangi oleh tiga lingkaran kecil di sisi kanan. Prinsip keseimbangan ini disebut...",
            options: [
                "A. Keseimbangan Simetris",
                "B. Keseimbangan Asimetris",
                "C. Keseimbangan Radial",
                "D. Keseimbangan Monoton"
            ],
            correct: 1,
            explanation: "Benar! Keseimbangan Asimetris terjadi ketika objek kiri dan kanan tidak sama persis bentuk/ukurannya, namun memiliki bobot visual yang seimbang."
        },
        {
            title: "Gerbang 4: Labirin Titik Fokus (Emphasis)",
            story: "Kamu terjebak dalam labirin pola berulang yang memusingkan. Untuk menemukan jalan keluar, kamu harus mencari 'Center of Interest' atau pusat perhatian.",
            svg: `<svg viewBox="0 0 200 100">
                    <circle cx="40" cy="30" r="12" fill="#95a5a6"/>
                    <circle cx="80" cy="30" r="12" fill="#95a5a6"/>
                    <circle cx="120" cy="30" r="12" fill="#95a5a6"/>
                    <circle cx="160" cy="30" r="12" fill="#95a5a6"/>
                    <circle cx="40" cy="70" r="12" fill="#95a5a6"/>
                    <circle cx="80" cy="70" r="12" fill="#95a5a6"/>
                    <polygon points="120,54 134,82 106,82" fill="#c0392b"/>
                    <circle cx="160" cy="70" r="12" fill="#95a5a6"/>
                  </svg>`,
            question: "Pada ilustrasi di atas, segitiga merah menjadi pusat perhatian di antara lingkaran abu-abu. Teknik menciptakan fokus ini menggunakan prinsip...",
            options: [
                "A. Kontras (Perbedaan warna dan bentuk)",
                "B. Kesatuan (Unity)",
                "C. Proporsi (Perbandingan ukuran)",
                "D. Harmoni (Keselarasan)"
            ],
            correct: 0,
            explanation: "Cerdas! Kontras warna (merah vs abu-abu) dan kontras bentuk (segitiga vs lingkaran) efektif menciptakan Emphasis/Pusat Perhatian."
        },
        {
            title: "Gerbang Terakhir: Menara Ruang Positif & Negatif",
            story: "Inilah gerbang terakhir menuju inti Dunia Dwimatra! Sang Penjaga Agung menguji kepekaan matamu dalam melihat hubungan antara objek utama dan latar belakangnya.",
            svg: `<svg viewBox="0 0 200 100">
                    <rect x="20" y="10" width="160" height="80" fill="#2c3e50"/>
                    <circle cx="100" cy="50" r="25" fill="#ffffff"/>
                  </svg>`,
            question: "Dalam karya Nirmana Dwimatra, area yang ditempati oleh bentuk/objek utama (seperti lingkaran putih di tengah) disebut...",
            options: [
                "A. Ruang Negatif (Negative Space)",
                "B. Ruang Positif (Positive Space)",
                "C. Ruang Tiga Dimensi",
                "D. Bidang Maya"
            ],
            correct: 1,
            explanation: "Sempurna! Bentuk atau objek utama yang menjadi fokus disebut Ruang Positif, sedangkan area kosong di sekitarnya disebut Ruang Negatif."
        }
    ];

    let playerName = "";
    let playerClass = "";
    let currentLevel = 0;
    let score = 0;
    let answered = false;

    // Handle Login
    document.getElementById('login-
  
