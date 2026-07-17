<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Yamraj Ka Samay - Ultimate Alarm App</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: radial-gradient(circle at center, #2d0b0b, #090202);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #fff;
            padding: 20px;
        }

        /* Glassmorphism Card Container with Red/Orange Theme for Yamraj */
        .app-container {
            background: rgba(255, 255, 255, 0.02);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(239, 68, 68, 0.2);
            padding: 2.5rem;
            border-radius: 24px;
            width: 90%;
            max-width: 440px;
            text-align: center;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.7), 
                        inset 0 1px 0 rgba(239, 68, 68, 0.1);
        }

        h1 {
            font-size: 1.6rem;
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 1.5rem;
            color: #ef4444;
            text-shadow: 0 0 15px rgba(239, 68, 68, 0.6);
        }

        /* Digital Clock Display */
        .clock-display {
            font-size: 3.5rem;
            font-weight: 700;
            font-variant-numeric: tabular-nums;
            margin-bottom: 1.5rem;
            background: linear-gradient(45deg, #ef4444, #f97316, #b91c1c);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 2px 8px rgba(239, 68, 68, 0.4));
        }

        /* Settings & Controls */
        .controls-group {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 2rem;
        }

        .time-row {
            display: flex;
            gap: 10px;
        }

        input[type="time"], select {
            background: rgba(255, 255, 255, 0.07);
            border: 1px solid rgba(239, 68, 68, 0.3);
            padding: 0.8rem;
            border-radius: 12px;
            color: #fff;
            font-size: 1rem;
            outline: none;
            transition: all 0.3s ease;
            width: 100%;
        }

        input[type="time"] {
            flex: 1;
        }

        select option {
            background: #1a0505;
            color: #fff;
        }

        input[type="time"]:focus, select:focus {
            border-color: #f97316;
            box-shadow: 0 0 10px rgba(249, 115, 22, 0.5);
        }

        /* Tone & Preview Row */
        .tone-row {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .preview-btn {
            background: linear-gradient(135deg, #4b5563, #374151);
            box-shadow: none;
            padding: 0.8rem 1rem;
            white-space: nowrap;
        }
        
        .preview-btn.playing {
            background: linear-gradient(135deg, #dc2626, #b91c1c);
            animation: pulseBg 0.5s infinite alternate;
        }

        /* Custom File Upload Styling */
        .file-upload-wrapper {
            display: none;
            animation: fadeIn 0.3s ease-in-out;
        }

        .file-label {
            display: block;
            background: rgba(239, 68, 68, 0.1);
            border: 1px dashed #ef4444;
            padding: 0.8rem;
            border-radius: 12px;
            cursor: pointer;
            font-size: 0.9rem;
            color: #ef4444;
            transition: all 0.3s;
        }

        .file-label:hover {
            background: rgba(239, 68, 68, 0.2);
        }

        input[type="file"] {
            display: none;
        }

        #file-name {
            display: block;
            font-size: 0.8rem;
            color: #f97316;
            margin-top: 5px;
            text-align: left;
            word-break: break-all;
        }

        /* Premium Buttons */
        button {
            background: linear-gradient(135deg, #ef4444, #f97316);
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 12px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(239, 68, 68, 0.4);
        }

        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(239, 68, 68, 0.6);
        }

        /* Alarms List */
        .alarms-list {
            text-align: left;
            max-height: 150px;
            overflow-y: auto;
        }

        .alarm-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(255, 255, 255, 0.05);
            padding: 0.8rem 1rem;
            border-radius: 12px;
            margin-bottom: 0.5rem;
            border-left: 4px solid #ef4444;
            animation: fadeIn 0.3s ease-in-out;
        }

        .alarm-item.active-ringing {
            border-left-color: #ef4444;
            background: rgba(239, 68, 68, 0.2);
            animation: pulseBg 1s infinite alternate;
        }

        .delete-btn {
            background: transparent;
            color: #ef4444;
            box-shadow: none;
            padding: 0.3rem 0.6rem;
            font-size: 0.9rem;
        }

        .delete-btn:hover {
            background: rgba(239, 68, 68, 0.1);
            box-shadow: none;
            transform: none;
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes pulseBg {
            from { box-shadow: 0 0 10px rgba(239, 68, 68, 0.2); }
            to { box-shadow: 0 0 20px rgba(239, 68, 68, 0.6); }
        }

        .alarms-list::-webkit-scrollbar {
            width: 5px;
        }
        .alarms-list::-webkit-scrollbar-thumb {
            background: rgba(255, 255, 255, 0.2);
            border-radius: 10px;
        }
    </style>
</head>
<body>

    <div class="app-container">
        <h1>Yamraj Ka Samay</h1>
        <div class="clock-display" id="clock">00:00:00</div>
        
        <div class="controls-group">
            <div class="time-row">
                <input type="time" id="alarm-time">
                <button id="set-alarm-btn">Set Alarm</button>
            </div>

            <div class="tone-row">
                <select id="tone-select">
                    <option value="classic">🎵 Classic Beep (Synth)</option>
                    <option value="siren">🚨 Sci-Fi Siren (Synth)</option>
                    <option value="arcade">👾 Retro Arcade (Synth)</option>
                    <option value="custom">📂 Device Se Upload Karein...</option>
                </select>
                <button id="preview-btn" class="preview-btn">▶ Preview</button>
            </div>

            <div class="file-upload-wrapper" id="upload-container">
                <label class="file-label" for="device-audio">
                    📁 Choose Song / Ringtone
                </label>
                <input type="file" id="device-audio" accept="audio/*">
                <span id="file-name">Koi file select nahi ki</span>
            </div>
        </div>

        <div class="alarms-list" id="alarms-container">
            </div>
    </div>

    <script>
        const clockDisplay = document.getElementById('clock');
        const alarmInput = document.getElementById('alarm-time');
        const setAlarmBtn = document.getElementById('set-alarm-btn');
        const alarmsContainer = document.getElementById('alarms-container');
        const toneSelect = document.getElementById('tone-select');
        const uploadContainer = document.getElementById('upload-container');
        const deviceAudioInput = document.getElementById('device-audio');
        const fileNameSpan = document.getElementById('file-name');
        const previewBtn = document.getElementById('preview-btn');

        let alarmsArray = [];
        let audioCtx = null;
        let alarmIntervalId = null;
        let previewIntervalId = null;
        let customAudioUrl = null;
        let isPreviewing = false;
        
        // HTML5 Audio element for custom device tracks
        const customAudioPlayer = new Audio();
        customAudioPlayer.loop = true;

        // 1. Show/Hide File Upload based on Dropdown selection
        toneSelect.addEventListener('change', () => {
            stopAllAudio(); // Change karte hi purana preview band ho jaye
            if (toneSelect.value === 'custom') {
                uploadContainer.style.display = 'block';
            } else {
                uploadContainer.style.display = 'none';
            }
        });

        // 2. Handle Device File Upload
        deviceAudioInput.addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (file) {
                if (customAudioUrl) URL.revokeObjectURL(customAudioUrl);
                customAudioUrl = URL.createObjectURL(file);
                fileNameSpan.innerText = `Selected: ${file.name}`;
                stopAllAudio(); // Nayi file aate hi purana audio player reset
            }
        });

        // 3. Live Clock Functionality
        function updateClock() {
            const now = new Date();
            let hours = String(now.getHours()).padStart(2, '0');
            let minutes = String(now.getMinutes()).padStart(2, '0');
            let seconds = String(now.getSeconds()).padStart(2, '0');
            
            clockDisplay.innerText = `${hours}:${minutes}:${seconds}`;

            const currentTimeString = `${hours}:${minutes}`;
            checkAlarms(currentTimeString);
        }

        // 4. Built-in Synthesizer Sound Engine (Web Audio API)
        let sirenToggle = false;
        function triggerSynthTone(type, targetCtx) {
            if (!targetCtx) return;

            let osc = targetCtx.createOscillator();
            let gain = targetCtx.createGain();
            osc.connect(gain);
            gain.connect(targetCtx.destination);

            let now = targetCtx.currentTime;

            if (type === 'classic') {
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(880, now);
                gain.gain.setValueAtTime(0.2, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.4);
                osc.start(now);
                osc.stop(now + 0.4);
            } 
            else if (type === 'siren') {
                osc.type = 'sine';
                osc.frequency.setValueAtTime(sirenToggle ? 500 : 1000, now);
                sirenToggle = !sirenToggle;
                gain.gain.setValueAtTime(0.3, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.5);
                osc.start(now);
                osc.stop(now + 0.5);
            } 
            else if (type === 'arcade') {
                osc.type = 'square';
                osc.frequency.setValueAtTime(400, now);
                osc.frequency.setValueAtTime(800, now + 0.15);
                gain.gain.setValueAtTime(0.15, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.3);
                osc.start(now);
                osc.stop(now + 0.3);
            }
        }

        // 5. Preview Button Click Handling
        previewBtn.addEventListener('click', () => {
            if (isPreviewing) {
                stopAllAudio();
            } else {
                // Agar custom selected hai aur file nahi hai toh alert do
                if (toneSelect.value === 'custom' && !customAudioUrl) {
                    alert("Pehle device se koi track select karo preview ke liye!");
                    return;
                }
                
                // Alarm agar baj raha hai toh use roko pehle preview ke liye
                stopAlarmAudio();
                
                isPreviewing = true;
                previewBtn.innerText = "⏹ Stop Preview";
                previewBtn.classList.add('playing');
                
                const selectedTone = toneSelect.value;
                if (selectedTone === 'custom') {
                    customAudioPlayer.src = customAudioUrl;
                    customAudioPlayer.play().catch(err => console.log(err));
                } else {
                    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                    previewIntervalId = setInterval(() => {
                        triggerSynthTone(selectedTone, audioCtx);
                    }, 600);
                }
            }
        });

        // 6. Start Actual Alarm Audio
        function startAlarmAudio() {
            if (alarmIntervalId || !customAudioPlayer.paused) return; // Already ringing

            // Alarm bajte waqt preview ko band kar do
            if (isPreviewing) stopAllAudio();

            const selectedTone = toneSelect.value;

            if (selectedTone === 'custom') {
                if (customAudioUrl) {
                    customAudioPlayer.src = customAudioUrl;
                    customAudioPlayer.play().catch(err => console.log(err));
                } else {
                    alert("Custom track missing! Inbuilt Beep bajj raha hai.");
                    toneSelect.value = 'classic';
                    startAlarmAudio();
                }
                return;
            }

            audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            alarmIntervalId = setInterval(() => {
                triggerSynthTone(selectedTone, audioCtx);
            }, 600);
        }

        // 7. Stop Methods
        function stopAlarmAudio() {
            customAudioPlayer.pause();
            customAudioPlayer.currentTime = 0;

            if (alarmIntervalId) {
                clearInterval(alarmIntervalId);
                alarmIntervalId = null;
            }
            if (audioCtx && !isPreviewing) {
                audioCtx.close();
                audioCtx = null;
            }
        }

        function stopAllAudio() {
            // Reset Preview State
            isPreviewing = false;
            previewBtn.innerText = "▶ Preview";
            previewBtn.classList.remove('playing');

            if (previewIntervalId) {
                clearInterval(previewIntervalId);
                previewIntervalId = null;
            }

            stopAlarmAudio();

            if (audioCtx) {
                audioCtx.close();
                audioCtx = null;
            }
        }

        // 8. Add Alarm List Logics
        setAlarmBtn.addEventListener('click', () => {
            const timeVal = alarmInput.value;
            if (!timeVal) {
                alert("Pehle sahi time chuno! ⏰");
                return;
            }
            if (alarmsArray.includes(timeVal)) {
                alert("Yeh time pehle se set hai!");
                return;
            }

            alarmsArray.push(timeVal);
            renderAlarms();
            alarmInput.value = '';
        });

        function renderAlarms() {
            alarmsContainer.innerHTML = '';
            alarmsArray.sort().forEach((time) => {
                const item = document.createElement('div');
                item.className = 'alarm-item';
                item.setAttribute('data-time', time);
                item.innerHTML = `
                    <span>⏰ ${time}</span>
                    <button class="delete-btn" onclick="deleteAlarm('${time}')">Delete</button>
                `;
                alarmsContainer.appendChild(item);
            });
        }

        window.deleteAlarm = function(time) {
            alarmsArray = alarmsArray.filter(t => t !== time);
            renderAlarms();
            stopAllAudio();
        };

        function checkAlarms(currentTime) {
            if (alarmsArray.includes(currentTime)) {
                startAlarmAudio();
                
                const activeAlarmDOM = document.querySelector(`[data-time="${currentTime}"]`);
                if (activeAlarmDOM && !activeAlarmDOM.classList.contains('active-ringing')) {
                    activeAlarmDOM.classList.add('active-ringing');
                    const btn = activeAlarmDOM.querySelector('.delete-btn');
                    btn.innerText = "STOP";
                }
            }
        }

        // Initialize App
        setInterval(updateClock, 1000);
        updateClock();
    </script>
</body>
</html>
