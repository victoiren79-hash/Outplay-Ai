Here's your updated README:

---

# Outplay AI

> *See your conflict play out before you live it.*

Outplay AI is an AI-powered short drama director that transforms your real-life difficult conversations into three cinematic anime outcomes — before you ever have to live them.

---

## The Problem

Most people freeze in high-stakes conversations — asking for a raise, setting a boundary, confronting a coworker — because they have no idea how their approach will land. They only find out after it's too late.

## The Solution

Outplay AI shows you the outcome before you walk into the room.

You describe your real conflict. Outplay AI's 6-agent pipeline writes, directs, and generates three short anime dramas showing exactly how the conversation plays out depending on your approach. Then it gives you a real-life script to use.

---

## Demo

🎬 [Watch the demo video](#)

🌐 [Live app](#)

---

## How It Works

```
You describe your conflict
         ↓
[ Agent 1: Profiler ]
Analyzes conflict type, power dynamics, emotional triggers
         ↓
[ Agent 2: Screenwriter ]
Writes 3 divergent scripts — Aggressive, Passive, Assertive
         ↓
[ Agent 3: Shot Director ]
Breaks each script into 5 shots with visual directions
         ↓
[ Agent 4: Prompt Engineer ]
Converts each shot into an optimized anime generation prompt
         ↓
[ Agent 5: Budget Manager ]
Allocates token budget intelligently across all 15 shots
         ↓
[ Agent 6: Debrief Coach ]
Analyzes all three outcomes and writes your real-life playbook
         ↓
Three anime dramas play side by side
You watch. You learn. You go win the conversation.
```

---

## The 6 Agents

### 1. Profiler
Receives your raw scenario and returns a structured psychological profile of the conflict — including conflict type, power dynamic, emotional triggers, and stakes level. Every other agent builds on this foundation.

### 2. Screenwriter
Takes the Profiler output and writes three complete scripts simultaneously. Each script has distinct dialogue and scene descriptions tailored to a specific behavioral path — aggressive, passive, or assertive.

### 3. Shot Director
Breaks each script into 5 cinematic shots with explicit visual directions. The three paths use intentionally different visual languages — red tones and tight framing for aggressive, muted blues and wide shots for passive, warm golds and balanced framing for assertive.

### 4. Prompt Engineer
Converts every shot direction into a Wan-ready video generation prompt, automatically prepending the project's optimized seinen anime style prefix to ensure visual consistency across all generated scenes.

### 5. Budget Manager
Reviews all 15 generation prompts alongside the remaining credit balance and assigns each shot a priority level. High-priority shots — the emotionally critical moments — get full-duration generation. Lower-priority shots are compressed. This ensures maximum dramatic impact within the available token budget.

### 6. Debrief Coach
After all three dramas are generated, the Debrief Coach analyzes the scripts and outcomes to produce a psychological breakdown of why the assertive path worked — and gives the user a concrete, word-for-word script they can use in their real conversation.

---

## Visual Language

Outplay AI uses **seinen/corporate anime style** deliberately.

Anime's visual grammar — posture, eye contact, color temperature, framing — communicates emotional state faster than any other visual format. A single frame tells you whether a character is dominant, defeated, or composed. This makes the contrast between the three paths immediately readable without narration or explanation.

Realistic video generation was considered and rejected. Photorealistic human faces and body language are inconsistent in current generation models and risk the uncanny valley — which would undermine the emotional impact the product depends on.

---

## Token Budget Strategy

Most AI video pipelines treat all generations equally and run out of budget before the most important scenes. Outplay AI solves this with Agent 5, the Budget Manager.

Before any video is generated, the Budget Manager reviews all 15 planned shots and ranks them by emotional importance. The confrontation peak and resolution moment of the assertive path are always high priority. Establishing shots and transitional scenes are compressed. This means Outplay AI consistently produces its most impactful scenes at full quality regardless of remaining credits.

---

## Architecture

![Architecture Diagram](docs/architecture.png)

See [`docs/architecture.png`](docs/architecture.png) for the full system diagram.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Vercel Serverless Functions |
| AI Agents | Qwen via Qwen Cloud |
| Video Generation | Wan by Alibaba Cloud |
| Hosting | Vercel |
| Infrastructure | Alibaba Cloud |

---

## Alibaba Cloud Services

See [`alibaba-cloud-proof.js`](alibaba-cloud-proof.js) for explicit documentation of all Alibaba Cloud services used in this project.

| Service | Usage |
|---|---|
| DashScope API — Qwen LLM | Powers all 6 AI agents |
| DashScope API — Wan Video Generation | Generates all anime scenes |

---

## Example

**Input:**
> "I want to ask my toxic boss for a raise"

**Output:**
- 🔴 **Aggressive path** — You let emotion take over. The meeting fails.
- 🔵 **Passive path** — You stay silent. Nothing changes.
- 🟡 **Assertive path** — You negotiate strategically. You win.
- 📋 **Your real-life script** — Word for word, what to say when you walk in tomorrow.

---

## Track

This project is submitted to **Track 2: AI Showrunner** of the Global AI Hackathon Series with Qwen Cloud.

---

## License

MIT — see [LICENSE](LICENSE) for details.
