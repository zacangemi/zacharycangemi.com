# zacharycangemi.com

Source for [zacharycangemi.com](https://zacharycangemi.com) — Zachary Cangemi's personal portfolio site.

The landing page for **Project Arrival** — my pivot from Senior Data Scientist to AI Researcher. Links out to the work that proves it: shipped projects, the Owning Your Agent trilogy, hardware builds, writing, and how to reach me.

- **Live site:** https://zacharycangemi.com
- **Blog (separate):** https://blog.zacharycangemi.com

---

## Stack

Vanilla HTML, CSS, and JavaScript. No build step, no framework, no bundler. Static files served as-is via GitHub Pages with a custom domain (`CNAME` → Route 53 DNS pointing at GitHub Pages). Loads fast on any connection.

## Structure

| File | Purpose |
|---|---|
| `index.html` | Home |
| `about.html` | Bio |
| `skills.html` | Skill grid |
| `portfolio.html` | Featured projects (cards) |
| `blog.html` | Index that links out to blog.zacharycangemi.com |
| `contact.html` | Contact form (Formspree) + social links |
| `404.html` | Custom not-found page |
| `rickroll.html` | Easter egg |
| `css/style.css` | All styles |
| `CNAME` | Custom-domain config for GitHub Pages |
| `sitemap.xml`, `robots.txt` | SEO |

## Featured projects (in portfolio.html order)

- [AutoLab: Running, Using and Verifying Local Coding Agents](https://github.com/zacangemi/auto-lab) — a working prototype that runs local coding agents and verifies their private GitHub milestones.
- [Tuning Qwen and DeepSeek on Three RTX 3090s](https://github.com/zacangemi/three-3090-inference-recipes) — Qwen and DeepSeek prefill, decode and expert placement through a 262,144-token context.
- [Adding a Third RTX 3090 to My AI Cluster](https://github.com/zacangemi/local-llm-infrastructure-v3) — purchasing, fitting and qualifying the third GPU.
- [`owning-your-agent-part-2`](https://github.com/zacangemi/owning-your-agent-part-2) — Module 2: Qwen3.8-27B-FP8 inference research and a private Hermes/WHOOP morning agent on dual RTX 3090s. **Shipped.**
- [`local-llm-inference-lab`](https://github.com/zacangemi/local-llm-inference-lab) — **Go Big or Go Home, Part 3 — The Inference Lab: Multi-Model Benchmarking with vLLM, llama.cpp, and Agentic Workflows**: reproducible performance, context-scaling, multimodal, and agentic evaluation on the V2 server. **Research in progress.**
- [`local-llm-infrastructure-v2-commissioning`](https://github.com/zacangemi/local-llm-infrastructure-v2-commissioning) — **Go Big or Go Home, Part 2 — Commissioning the New Threadripper PRO AI Cluster**: evidence-led CPU, memory, GPU, VRAM, NCCL, thermal, networking, and recovery validation. **Publication in progress.**
- [`local-llm-infrastructure-v2`](https://github.com/zacangemi/local-llm-infrastructure-v2) — **Go Big or Go Home, Part 1 — Dual RTX 3090 Threadripper PRO AI Cluster**: the published 128 GB server rebuild, including architecture, airflow, cost, assembly, and privacy-audited public documentation. [Read the Part 1 build article](https://blog.zacharycangemi.com/2026/08/18/my-new-ai-cluster-go-big-or-go-home-part-1/).
- [`owning-your-agent`](https://github.com/zacangemi/owning-your-agent) — Module 1 (shipped): local agentic work with Hermes Agent on dual RTX 3090s (Qwen3.5-27B + GLM-4.7-Flash at 96K context). Companion to the [Module 1 blog post](https://blog.zacharycangemi.com/2026/05/20/owning-your-agent-part-1-local-agentic-work-with-hermes-on-dual-rtx-3090s/).
- [`local-llm-infrastructure`](https://github.com/zacangemi/local-llm-infrastructure) — the dual RTX 3090 build that hosts the inference stack (48 GB VRAM).
- [`melange`](https://github.com/zacangemi/melange) — Apple Silicon LLM memory profiler in Rust.
- This repo ([`zacharycangemi.com`](https://github.com/zacangemi/zacharycangemi.com)) — the site itself.

## Local development

No build required. From the repo root, any of these works:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
npx serve .                   # if you have Node installed
open index.html               # or just open files directly in a browser
```

## Deployment

Pushes to `main` are auto-published by GitHub Pages. The custom domain is wired via the `CNAME` file at the repo root plus Route 53 records pointing `zacharycangemi.com` at `zacangemi.github.io`.

## License

MIT for the source code (HTML, CSS, JS). Image and surfboard graphic assets are under their respective licenses — see `css/` for vendor licenses (e.g. `License for Surfing File from mrbrownjeremy.pdf`).

## Contact

[zacharycangemi.com/contact.html](https://zacharycangemi.com/contact.html) · [GitHub](https://github.com/zacangemi) · [LinkedIn](https://www.linkedin.com/in/zacharycangemi/)
