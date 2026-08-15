# Nexus IP Group — Website Build Instructions (GoDaddy Website Builder)

This is a section-by-section script for building the Nexus IP Group homepage in
GoDaddy's **Websites + Marketing** editor (the one at your
`websites.godaddy.com/.../editor/...` link), based on the mockup you shared.
Follow it top to bottom. Each phase tells you what to add, the exact copy to
paste in, and which colors to set.

A note on tooling: GoDaddy's editor is a private, logged-in drag-and-drop tool
with no code or API access, so this has to be a guide *you* execute in the
browser rather than something I can drive directly. See the bottom of this
doc for whether GoDaddy is the right long-term home for this site.

---

## 0. Before you start — gather assets

Have these ready to upload:

- **Logo**: the interlocking blue/orange "N" mark + "NEXUS INTELLIGENT PROCESS
  GROUP" wordmark (transparent PNG or SVG, at least 500px wide).
- **Headshot photo**: the "About Nexus IP Group" photo (person at a multi-monitor
  desk).
- **3 project photos**: office building exterior (banking), hospital exterior
  (healthcare), clinician with patient (healthcare operations).
- **Platform/tool logos**: ServiceNow (now), App Engine, UI Builder, Workflow
  Design Studio, Claude, Figma — use official logo assets from each vendor's
  brand/press page (don't screenshot them).
- **Brand color palette** (set these once, use everywhere):

| Role | Hex | Used for |
|---|---|---|
| Navy (primary dark) | `#0B1F3A` | Header/hero/footer backgrounds |
| Blue (primary accent) | `#2E7CF0` | Links, icons, "Claude" gradient start |
| Purple (secondary accent) | `#8B5CF6` | "Claude" gradient end, AI icon |
| Orange (CTA) | `#F5A623` | All buttons ("Let's Talk", "Let's Build...", "Start a Conversation") |
| Teal (icon accent) | `#17A2B8` | Automate/workflow icons |
| Green (icon accent) | `#3CB878` | Optimize/step 5 icon |
| Light background | `#F4F7FB` | Section backgrounds between navy blocks |
| Light blue panel | `#E9F1FC` | "Our Strengths" box |

- **Fonts**: a clean geometric sans for headings (GoDaddy's built-in
  "Montserrat" or "Poppins" is a close match) and a simple sans for body text
  (GoDaddy's "Open Sans" or "Inter").

---

## 1. Site-wide brand setup

1. Open your project at the GoDaddy editor link.
2. Go to **Design → Site Design** (or the paint-roller icon).
3. Under **Colors**, create a custom palette using the hex codes above —
   set Navy as your "Dark" theme color, Orange as your "Accent/Button" color,
   Blue as your "Primary" color.
4. Under **Fonts**, set your Heading font and Body font per above.
5. Go to **Settings → Business Info** and upload the logo. Set business name
   to "Nexus Intelligent Process Group" and tagline to "Evolution, Not
   Revolution."
6. Go to **Settings → SEO** and set the site title to
   `Nexus IP Group | Intelligent Process Solutions & AI-Enabled Workflows`
   and a meta description summarizing the About section copy below.

---

## 2. Header & navigation

1. In the header block, place the logo top-left.
2. Add nav menu items in this order: **Home, About, What We Do, Our
   Approach, Solutions, Why Nexus, Contact**. Link each to a page or an
   anchor/section on the homepage (GoDaddy lets you link nav items to
   in-page sections — use that instead of separate pages for a single-page
   site, or build them as real pages if you want individual URLs).
3. Add a button on the far right: **"Let's Talk"**, pill-shaped, Blue
   background (`#2E7CF0`), white text. Link it to your contact section/page.

---

## 3. Hero section

1. Add Section → choose a **full-width hero with image/graphic on one side,
   text on the other**.
2. Background: Navy (`#0B1F3A`). If GoDaddy's layout supports a background
   image, use a dark cityscape/circuit photo behind the whole section (or a
   navy solid — the graphic on the right can be the visual focus instead).
3. Small eyebrow text, top-right of the section: `Evolution, Not Revolution.`
   with a second line underneath in a lighter weight:
   `The more things change... the more they stay the same.`
4. Headline (large, white, two lines):
   ```
   From COBOL
   to Claude™
   ```
   Style "COBOL" in white and "Claude™" in a blue-to-purple gradient text
   effect if GoDaddy's text tool supports gradient fills; otherwise render it
   in solid Blue (`#2E7CF0`) as the closest single-color match.
5. Subheadline: `Same Logic. New Syntax. Better Outcomes.`
6. Body paragraph:
   ```
   Technology changes. Processes evolve.
   The fundamentals remain the same —
   solve the problem with the tools you have.
   ```
7. Button: **"Let's Build What's Next →"**, Orange (`#F5A623`) background,
   navy text, rounded corners. Link to Contact.
8. Right side: upload/insert a graphic showing a timeline — three labeled
   points connected by a light trail: **COBOL (Past)** → **Enterprise
   Systems (Present)** → **AI Claude (Future)**, ending in a brain/network
   graphic. If you don't have this exact graphic, either commission one (a
   designer or an AI image tool) or use a simpler 3-icon horizontal timeline
   using GoDaddy's built-in icon library as a placeholder until custom art
   is ready.

---

## 4. "Connecting People, Processes and Technology" + Strengths

Add a two-column section, light background (`#F4F7FB`).

**Left column:**
1. Heading: `Connecting People, Processes and Technology` (with a short
   orange vertical accent bar to the left of the heading, if the layout
   supports it).
2. Body copy:
   ```
   Nexus Intelligent Process Group LLC helps organizations design,
   build and optimize intelligent process solutions that drive real
   business value. We combine decades of enterprise experience with
   modern AI tools to deliver scalable, practical solutions that work.
   ```
3. Below that, a 3-step icon row with arrows between them:
   - **Connect** — People, systems and data
   - **Automate** — Intelligent workflows
   - **Optimize** — For measurable outcomes

**Right column:** a boxed panel, light blue background (`#E9F1FC`), rounded
corners, titled **"Our Strengths"**, with two sub-columns of bullet items
(icon + label each):

| Left sub-column | Right sub-column |
|---|---|
| ServiceNow Platform Expertise | Solution Architecture |
| Workflow Automation | Enterprise Integrations |
| AI-Assisted Development | Executive Demonstrations |
| Rapid Prototyping | Customer Solution Design |

Use GoDaddy's icon library to pick a matching simple line icon for each
(cloud, workflow/nodes, sparkle/AI, lightning bolt, cube, org-chart, monitor,
person).

---

## 5. Featured Platforms & Tools band

1. Add a full-width dark navy strip section.
2. Left-aligned label: **"Featured Platforms & Tools"**.
3. Row of 6–7 logo tiles, evenly spaced, each on a small rounded dark card:
   ServiceNow, App Engine, UI Builder, Workflow Design Studio, Claude, AI
   Agents, Figma. Use official vendor logo files (upload as images), not
   text.

---

## 6. Recent Project Highlights

1. Add Section → **3-column card grid**, light background.
2. Heading: `Recent Project Highlights`, subtext: `Real-world solutions.
   Measurable impact.`
3. Each card = photo on top, then title/client, then a short description,
   then small pill tags at the bottom.

| Card | Title / Client | Description | Tags |
|---|---|---|---|
| 1 | Enterprise Banking — National Bank of Canada | Estate management platform with AI-assisted document processing and workflow automation. | ServiceNow, AI, Workflows |
| 2 | Healthcare — Jefferson Health | Acquisition management platform with portfolio management and executive dashboards. | Workflow, Dashboards, EPM |
| 3 | Healthcare Operations — TridentCare | Intelligent order management with AI-enhanced workflows. | Automation, AI, Operations |

Style tags as small rounded pills, alternating blue/light-blue/dark
backgrounds as shown in the mockup.

> **Note:** Only include real client names here if you have permission to
> publicly reference them. If any of these engagements are under NDA, swap
> the client name for an industry description (e.g. "A top-5 Canadian bank")
> before publishing.

---

## 7. About Nexus IP Group + What We Do

Two-column section.

**Left/top: "About Nexus IP Group"**
1. Heading: `About Nexus IP Group`.
2. Insert the headshot photo (person at multi-monitor desk), with a text
   overlay in the top-right corner of the image reading:
   ```
   Logic doesn't change.
   Just the syntax.
   ```
3. Body copy (three short paragraphs):
   ```
   Built on 40+ years of industry experience — including a decade at
   EMC and 10+ years at ServiceNow — Nexus was founded to help
   organizations navigate what's next with confidence.

   We've lived through many technology shifts. AI is the next
   evolution — not a revolution.

   Processes will continue to evolve as the natural order of things.
   That's why we named the company Nexus — the connection of
   intelligent processes.
   ```

**Below: "What We Do"**
1. Heading: `What We Do`, subtext: `From strategy to execution, we deliver
   end-to-end solutions.`
2. 4-card icon grid (2x2 or 1x4 depending on width):

| Icon | Title | Description |
|---|---|---|
| Lightbulb (orange) | Solution Design & Architecture | Translate business needs into scalable technology solutions. |
| Gears (teal) | Application Development | Custom apps, workspaces, dashboards and workflows. |
| Cloud (blue) | Integrations & APIs | Connect systems, data and processes across the enterprise. |
| Brain (purple) | AI-Enabled Solutions | Use AI tools and agents to accelerate development and enhance workflows. |

---

## 8. Our Approach (5-step process)

1. Heading: `Our Approach`, subtext: `A proven, collaborative process that
   delivers results.`
2. Add a 5-step horizontal process layout (GoDaddy has a "Steps/Process"
   section template — use that, or a 5-column grid with connecting arrows).
3. Number each step in a colored circle, left to right:

| # | Color | Title | Description |
|---|---|---|---|
| 1 | Blue `#2E7CF0` | Discover | Understand goals, challenges and opportunities. |
| 2 | Teal `#17A2B8` | Design | Architect the solution and validate value. |
| 3 | Purple `#8B5CF6` | Build | Develop, integrate and test. |
| 4 | Orange `#F5A623` | Deploy | Launch and enable adoption. |
| 5 | Green `#3CB878` | Optimize | Measure, refine and scale. |

---

## 9. "Ready to Connect?" CTA band

1. Add a full-width dark navy section, with a subtle network/globe graphic
   as the background (GoDaddy's stock image library has network/particle
   images — search "network" or "connections").
2. Heading: `Ready to Connect?`
3. Body: `Let's discuss how Nexus IP Group can help your organization build
   smarter, faster and more efficiently.`
4. Button: **"Start a Conversation →"**, Orange background, navy text. Link
   to Contact.
5. Right side: large version of the Nexus logo, with the line
   `Connect • Automate • Optimize` underneath it.

---

## 10. Footer

1. Background: navy, optionally with a faded network-graphic overlay.
2. Logo top-left (small version).
3. Four items in a row (stack on mobile):
   - `Nexus Intelligent Process Group LLC` / `Estero, Florida`
   - Email icon + `tomcullen010@gmail.com` (make it a `mailto:` link)
   - LinkedIn icon + `linkedin.com/in/tom-cullen-0b0570` (link to your
     actual LinkedIn profile URL)
   - Italic quote: `"Evolution, Not Revolution."` — `From Cobol to Claude`

---

## 11. Publish & connect your domain

1. Preview on both desktop and mobile (GoDaddy's editor has a device
   toggle) — check that the 3-column and 5-step sections stack cleanly on
   mobile.
2. Click **Publish**.
3. Go to **Settings → Domain** and connect your purchased domain (or buy one
   through GoDaddy if you haven't yet) so the site isn't stuck on the
   default `godaddysites.com` subdomain.
4. Set up SSL (GoDaddy does this automatically once a custom domain is
   connected) and confirm the site loads on `https://`.

---

## 12. Keeping it current

- **Content edits**: click directly on any text/image in the live editor —
  no code, no republishing pipeline. Changes go live on Publish.
- **Reusable brand kit**: because you set colors/fonts once in Site Design
  (step 1), any new section you add will inherit them automatically —
  keeps future edits consistent without re-picking colors each time.
- **New case studies**: duplicate one of the 3 project cards (most GoDaddy
  section blocks support "duplicate item") rather than rebuilding from
  scratch.
- **Backups**: GoDaddy doesn't do git-style version history — before major
  redesigns, screenshot the current site or export/save a copy of key copy
  blocks somewhere durable (e.g., this repo).
- **Analytics**: connect Google Analytics or GoDaddy's built-in site
  analytics under **Marketing → Analytics** to track what's working.

---

## Is GoDaddy the right long-term tool?

Short answer: **yes, stick with it** — you already have this project started,
it's genuinely no-code (good for "keeping it current" yourself), and this
design translates cleanly into its section-based editor. The tradeoffs worth
knowing:

- **GoDaddy Website Builder** (what you're using): fastest to keep updated
  yourself, cheapest, but limited custom layout control and it's a locked-in
  format (can't export the code).
- **Framer**: much more design freedom (this mockup's gradients/custom
  graphics would look more precise), still no-code, but steeper learning
  curve and pricier.
- **Squarespace/Wix**: similar tradeoffs to GoDaddy, marginally more design
  flexibility, more expensive.
- **Custom code (React/Next.js) hosted on Vercel**: full design fidelity to
  the mockup, but every future edit needs a developer (or a Claude Code
  session) — not something you'd casually "keep current" yourself.

Given you specifically want to keep it current yourself, GoDaddy's editor
following the steps above is the right call. Revisit Framer only if you
later want pixel-perfect custom graphics (like the COBOL→Claude timeline
art) that GoDaddy's section templates can't quite reproduce.
