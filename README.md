<!DOCTYPE html>
<html lang="ja">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta charset="UTF-8">
<title>NeuroVoice Test</title>
<style>
body { font-family: sans-serif; text-align: center; padding: 30px; }
button { font-size: 22px; padding: 15px; }
#result { margin-top: 20px; font-size: 26px; }
</style>
</head>
<body>

<h2>声の反応テスト</h2>
<p>「ピッ」のあとに「パ」と言ってください</p>
<button onclick="start()">開始</button>
<div id="result"></div>

<script>
let audioCtx;
let analyser;
let dataArray;
let bufferLength;
let started = false;
let beepTime = null;

async function start() {
    if (started) return;
    started = true;

    document.getElementById("result").innerText = "準備中...";

    audioCtx = new (window.AudioContext || window.webkitAudioContext)();

    // iOS対策：resume必須
    await audioCtx.resume();

    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    const source = audioCtx.createMediaStreamSource(stream);

    analyser = audioCtx.createAnalyser();
    analyser.fftSize = 2048;
    source.connect(analyser);

    bufferLength = analyser.fftSize;
    dataArray = new Float32Array(bufferLength);

    document.getElementById("result").innerText = "待機中...";

    setTimeout(() => {
        playBeep();
        detect();
    }, 1500);
}

function playBeep() {
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();

    osc.frequency.value = 1000;
    gain.gain.value = 0.2;

    osc.connect(gain);
    gain.connect(audioCtx.destination);

    osc.start();
    osc.stop(audioCtx.currentTime + 0.1);

    beepTime = performance.now();
}

function detect() {
    function loop() {
        analyser.getFloatTimeDomainData(dataArray);

        let sum = 0;
        for (let i = 0; i < bufferLength; i++) {
            sum += dataArray[i] * dataArray[i];
        }
        let rms = Math.sqrt(sum / bufferLength);

        if (rms > 0.06 && beepTime !== null) {
            let rt = performance.now() - beepTime;
            document.getElementById("result").innerText =
                "反応時間: " + Math.round(rt) + " ms";
            return;
        }

        requestAnimationFrame(loop);
    }
    loop();
}
</script>

</body>
</html>
