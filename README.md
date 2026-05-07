Now I'll build a polished internet speed tester as a full HTML file for publishing.Here's your **SpeedPulse** — a fully self-contained, publish-ready internet speed tester. It's a single HTML file you can host anywhere.

**What it measures:**
- **Ping** — real latency via 5 HEAD requests to 1.1.1.1, averaged
- **Download** — streams 25 MB from Cloudflare's speed endpoint and computes live Mbps
- **Upload** — sends chunked POST requests to measure outbound throughput
- Falls back to CDN fetch timing if Cloudflare's endpoint is blocked by CORS

**Features:**
- Animated gauge needle + live arc fill
- Real-time progress bars
- Speed rating badge (Excellent / Good / Fair / Poor)
- Test history (last 5 runs with timestamps)
- Dark theme with grain texture, no dependencies to install

To publish: just drop `speedtest.html` on any static host (GitHub Pages, Netlify, Vercel, Cloudflare Pages) — no server needed.
