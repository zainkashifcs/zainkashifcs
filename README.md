<img src="assets/hero.webp" alt="Ink-wash landscape in motion: two figures on a rocky headland above a wide estuary, mist drifting across the far hills, with the name Zain Kashif set across the lower left." width="100%">

First-year Computer Science at the University of Nottingham. I build simulation engines, games and
tools, mostly in C++ and TypeScript.

[Portfolio](https://zainkashifcs.github.io/) &nbsp; &nbsp; [LinkedIn](https://www.linkedin.com/in/zain-kashif-uk/)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/hdr-eng-dark.jpg"><img src="assets/hdr-eng-light.jpg" alt="Independent Engineering" width="100%"></picture>

<a href="https://github.com/zainkashifcs/fourth-stump"><img src="assets/card-fourth.png" alt="The Fourth Stump viewer: Lord's, the WACA and Newlands side by side, each with a batter at the crease and an expected-value panel giving runs and dismissal probability for leaving and for playing the delivery." width="100%"></a>

### Fourth Stump

A fast bowler lands the ball just outside off stump, in the fourth-stump corridor. Should the batter
leave it or play it? The repository treats that as an expected-value decision, runs scored against the
cost of a wicket, and simulates it with a deterministic, zero-allocation C++20 Monte Carlo engine.

The engine is calibrated on Cricsheet ball-by-ball data for Lord's, the WACA and Newlands, parallelised
with OpenMP, tested with Catch2, bound to Python through pybind11, and compiled to WebAssembly with
Emscripten so the browser runs the same code as the command line. The viewer draws each delivery in
Three.js over a ground built in Blender.

`C++20` `OpenMP` `Catch2` `pybind11` `Emscripten` `WebAssembly` `Three.js` `Python`

[Repository](https://github.com/zainkashifcs/fourth-stump) &nbsp; &nbsp; [Run the engine](https://zainkashifcs.github.io/fourth-stump/viz/)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/div-dark.jpg"><img src="assets/div-light.jpg" alt="" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/hdr-hack-dark.jpg"><img src="assets/hdr-hack-light.jpg" alt="Hackathons" width="100%"></picture>

<a href="https://github.com/zainkashifcs/knowledge-empire"><img src="assets/card-ke.png" alt="Knowledge Empire in a browser: a hex map of one module's syllabus on a paper-textured field, the Interfaces hex open at the top and six fogged hexes below it, with a key explaining each hex state." width="100%"></a>

### Knowledge Empire

<p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/em-win-dark.png"><img src="assets/em-win-light.png" width="32" height="32" alt="First place emblem"></picture> <strong>Track winner, HackSheffield 11</strong></p>

Students clear hexes on a fog-of-war map of one module's syllabus by answering questions with the
Wi-Fi off. Gemini proposes the questions. Code throws out any whose source quote is missing from the
lecture PDF, and any that a second model, answering blind, gets different from the key. A named
lecturer then approves, edits or rejects every survivor before a student ever sees it.

Built at HackSheffield 11 on 28 and 29 November 2026. A Unity 6 client and a Next.js 16 lecturer tool,
sharing one campaign file.

`Unity 6` `C#` `Next.js 16` `TypeScript` `Gemini` `ElevenLabs` `Zod` `Vitest`

[Repository](https://github.com/zainkashifcs/knowledge-empire) &nbsp; &nbsp; [Play the sample map](https://knowledge-empire.vercel.app)

<a href="https://github.com/zainkashifcs/snowday"><img src="assets/card-snow.png" alt="Snow Day on the host screen: a snowboarder carving a trail down a pseudo-3D ski slope between pine trees, with a Y2K heads-up display showing a countdown at 53 seconds and a full rider health bar, beside a Windows-style sidebar holding the join QR code." width="100%"></a>

### Snow Day

<p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/em-thr-dark.png"><img src="assets/em-thr-light.png" width="32" height="32" alt="Third place emblem"></picture> <strong>Third place, HackNotts 26</strong></p>

One person stands on a real balance board and leans to dodge down a ski slope on the big screen.
Everyone else scans a QR code and flicks their phone to throw snowballs at them. The board is an ESP32
with an ADXL345 accelerometer that works out tilt from gravity and sends a steering value over USB
fifty times a second. The phones aim from where they were pointing a quarter of a second before the
flick, because the flick itself swings the phone and would ruin the aim.

Built at HackNotts 26 with Himank Karam, on the theme of the early 2000s. Sixty-five tests cover the
game rules, which are pure functions with no screen or network code.

`TypeScript` `Vite` `Node` `Socket.IO` `Web Serial` `Canvas 2D` `Arduino` `Vitest`

[Repository](https://github.com/zainkashifcs/snowday)

<a href="https://github.com/zainkashifcs/Capital-For-EveryOne"><img src="assets/card-cfe.png" alt="Capital For EveryOne on desktop: a credit card dashboard showing a current balance of 1,069.89 pounds, a bill due Friday 13 November, a duplicate-charge notice, a month-to-date spending summary and a daily spending chart, with the Dial assistant in the sidebar." width="100%"></a>

### Capital For EveryOne

<p><picture><source media="(prefers-color-scheme: dark)" srcset="assets/em-run-dark.png"><img src="assets/em-run-light.png" width="32" height="32" alt="Runner-up emblem"></picture> <strong>Runner-up, Capital One &quot;Make Credit Accessible&quot; challenge</strong></p>

A credit card app with one account and two views. Simple shows the few things that matter in plain
words. Detailed shows transactions, categories, statements and payments. Dial, the assistant in the
corner, answers questions by text or voice and reshapes the app when you tell it what you need. Every
figure comes from tested, deterministic code: the model reads requests and words the answers, and
never does the arithmetic.

Built at WHACK 2026 in a team of four.

`Next.js` `TypeScript` `React` `Tailwind CSS` `Vitest`

[Repository](https://github.com/zainkashifcs/Capital-For-EveryOne) &nbsp; &nbsp; [Open the prototype](https://capital-for-every-one.vercel.app)

<a href="https://github.com/zainkashifcs/five-nights-at-marshall-wace"><img src="assets/card-fnmw.png" alt="Five Nights at Marshall Wace: an alien console glowing against red fog, three example phrases in a procedurally drawn script with their meanings beneath, and word tiles along the bottom for building the answer." width="100%"></a>

### Five Nights at Marshall Wace

A language-learning horror game. Three alien consoles each speak a real Earth language written in a
procedurally drawn script. You get two or three example phrases with their meanings, work out the
grammar yourself, and build the answer from word tiles. Get it right and the glyphs decode into the
real script in front of you. Get it wrong and the glass cracks and the beast lunges.

A team entry, built at a hackathon.

[Repository](https://github.com/zainkashifcs/five-nights-at-marshall-wace)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/div-dark.jpg"><img src="assets/div-light.jpg" alt="" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/hdr-alg-dark.jpg"><img src="assets/hdr-alg-light.jpg" alt="Algorithms" width="100%"></picture>

Graphs, dynamic programming, number theory and computational geometry, written in C++ against the
clock. One file per problem.

[comp-program-grind](https://github.com/zainkashifcs/comp-program-grind)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/div-dark.jpg"><img src="assets/div-light.jpg" alt="" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/hdr-lab-dark.jpg"><img src="assets/hdr-lab-light.jpg" alt="Laboratory" width="100%"></picture>

Three smaller things worth reading on their own.

[**zainkashifcs.github.io**](https://zainkashifcs.github.io/) is a static portfolio site, written and
deployed by hand.

Inside Fourth Stump, the **Cricsheet scraper and calibrator** are the ingestion and parameter-fitting
pipeline that turns public ball-by-ball match data into the per-venue numbers the engine samples from.

Inside Snow Day, the **balance board firmware** detects whether an ADXL345 or an MPU-6050 is plugged
in, derives tilt from gravity, smooths it, and streams it over USB. A knob on an Arduino Mega stands
in when the board is not there.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/div-dark.jpg"><img src="assets/div-light.jpg" alt="" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/hdr-stack-dark.jpg"><img src="assets/hdr-stack-light.jpg" alt="Technical Stack" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.png"><img src="assets/stack-light.png" alt="Technology logos in a row: C++, Python, TypeScript, React, Next.js, Node.js, Tailwind CSS, Unity, Three.js, WebAssembly, Vite and Git." width="100%"></picture>

| | |
| --- | --- |
| Languages | C++20, Python, TypeScript, JavaScript, C# |
| Systems | OpenMP, Emscripten and WebAssembly, pybind11, Web Serial, Arduino |
| Web | Next.js, React, Node, Tailwind CSS, Vite, Socket.IO, Three.js, Canvas 2D |
| Tools | Unity 6, Blender, Git, GitHub Actions, uv, Catch2, Vitest, pytest, Zod |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/div-dark.jpg"><img src="assets/div-light.jpg" alt="" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/hdr-connect-dark.jpg"><img src="assets/hdr-connect-light.jpg" alt="Connect" width="100%"></picture>

[Portfolio](https://zainkashifcs.github.io/) &nbsp; &nbsp; [LinkedIn](https://www.linkedin.com/in/zain-kashif-uk/)
