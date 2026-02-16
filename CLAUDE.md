# framework-philosophy-site

## What
Two-wing minisite: (1) How the persistent-team framework can be perfected — roadmap from current state to ideal, (2) How the Diagonal philosophical lens applies consistently across disciplines.

## Architecture
- Single `index.html` file (self-contained HTML/CSS/JS)
- RTL Hebrew with LTR English blockquote support
- Sticky navigation, smooth scroll, active link highlighting
- Two wings separated by visual divider in nav
- Deployed to GitHub Pages: aosshalem-dev.github.io/framework-philosophy/

## Style
- Matches research site palette: #1a1a2e navy, #2a5a8a blue, #667eea accent, #ff8800 orange, #f5f5f8 bg
- Components: meaning boxes, blockquotes (Hebrew/English), timeline tables, highlight boxes

## Content Sources
- Wing 1 (Framework): audit.md, general_workflows.json, README.md
- Wing 2 (Diagonal): diagonal.md, team.json, raw_concepts.md (verbatim quotes only)

## Rules
1. **Human content is sacred.** Concepts #22 and #23 from raw_concepts.md quoted verbatim. Never rewrite.
2. **Don't duplicate framework-site.** Wing 1 is about WHERE NEXT, not what the framework IS.
3. **Single file.** Everything inline in index.html.
4. **No build tools, no dependencies.** Plain HTML/CSS/JS only.
5. **Primary sources.** Lead with THEIR OWN WORDS for diagonal content.
