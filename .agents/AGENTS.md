This repo is both an Obsidian vault and a Jekyll website for a tabletop RPG campaign.

The markdown files are the main source of truth.
The site is published with Jekyll, the Just the Docs theme, and GitHub Pages.

## First Steps

- Search existing notes before inventing new lore, NPCs, factions, places, mechanics, or names.
- Prefer local campaign files over memory.
- Treat `campaigns/`, `directory/`, `systems/`, `creatures/`, `misc/`, and similar content folders as campaign source material.
- Treat `_site/` and `.jekyll-cache/` as generated output. Do not edit them directly.
- Preserve Obsidian-friendly markdown and Jekyll/Liquid syntax.

## Project Shape

Common folders:

- `campaigns/`: session logs, campaign arcs, chapter pages, play reports.
- `directory/`: gazetteer entries for places, NPCs, factions, organisations, and setting material.
- `systems/`: rules, procedures, character templates, subsystems, and generators.
- `imgs/`: images used by markdown pages and galleries.
- `_includes/`: reusable Jekyll snippets.
- `_sass/`: Just the Docs theme customisation.
- `_data/`: tracked `_data/trade.json` holds live trade data synced by `.agents/scripts/sync_trade.py` (link, gallery, and last-modified metadata is extracted in-memory by the `oude-mechanismen` RubyGem).
- `.obsidian/`: Obsidian vault settings. Avoid changing unless explicitly asked.

## Writing Style

- Use British English, with a very small touch of psychedelia.
- Prefer short, readable sentences.
- For campaign prose, use one sentence per line when practical (especially when writing conversational answers).
- Keep practical procedures, references, or exports clear before making them stylish. Favour clarity over style here.
- Do not over-explain in published notes.
- When uncertainty exists, mark it rather than invent continuity.
- Skip a line between paragraphs, but not with bulleted lists.
- For oldtech, facilities, and resurrected relics, follow Gene Wolfe's four-phase naming protocol (see `## Oldtech Naming Protocol` below).
- For narrative prose, adopt Gene Wolfe's cadence (see `## Prose Cadence & Wolfean Register` below).

### Oldtech Naming Protocol

When proposing or creating names for oldtech artefacts, facilities, machines, and resurrected fauna, apply Gene Wolfe's four-phase protocol (reference: [`_gm-materials/digests/gene_wolfe_solar_cycle_analysis.md`](../_gm-materials/digests/gene_wolfe_solar_cycle_analysis.md#L59-L65)):

1. *Functional & Physical Deconstruction*: Strip the technology down to its raw geometry, material behaviour, and secondary degraded utility.
2. *Lexical Substitution / Pseudotranslation*: Never invent science-fiction techno-jargon. Substitute authentic archaic military, civic, heraldic, liturgical, or palaeontological terrestrial lexemes that describe the object's current social function, or use phonetically drifted historical surnames.
3. *Sensory Estrangement (Ostranenie)*: Frame descriptions through raw sensory impressions and folklore utility, burying any engineering clue inside a casual parenthetical aside.
4. *Delayed Taxonomic Traps*: When introducing an entity with a familiar historical label (e.g. *destrier*, *courier chough*), withhold its mechanical or anatomical divergence for subsequent encounters.

### Prose Cadence & Wolfean Register

In-setting campaign prose, session chronicles, and narrative descriptions should operationalise Gene Wolfe's cadence (reference: [`_gm-materials/digests/gene_wolfe_solar_cycle_analysis.md`](../_gm-materials/digests/gene_wolfe_solar_cycle_analysis.md#L24-L27)):

- *Anchor-and-Veil Structure*: Pair hyper-specific, grounded sensory anchors (corrosion, fractured glass, soiled silk, river fog) with cool, aristocratic composure, technical parenthetical clues, and detached philosophical aphorisms rationalising questionable deeds.
- *80/20 Clarity-to-Obscurity Ratio*: Maintain syntactic transparency and declarative economy across 80% of the sentence. Limit obscure or archaic terms to 20% (one or two precise nouns per sentence) to prevent purple parody.
- *Clinical Detachment*: Treat grotesque body horror, executions, and strange technologies with surgical, professional nonchalance rather than melodramatic flourish.

## Aesthetics

Later-earth retro psychedelic science fantasy.

- Moebius (Jean Giraud)
- Hayao Miyazaki
- Gene Wolfe
- Jack Vance
- Psychedelic Heavy Metal

## Campaign Canon & Content Generation

- Before adding or changing lore, search the repo with `rg`.
- When writing in-setting material, lean toward later-earth retro psychedelic science fantasy, but do not over-flourish.
- When the user proposes a new mechanic or setting element, help integrate it without flattening the weirdness.
- Existing local markdown is a stronger canon than new suggestions.
- Do not treat external sources/reference documents as canon unless the user explicitly asks to adapt them.
- When adding a new location, NPC, faction, creature, or rule, connect it to existing notes where appropriate.

### Canon hierarchy

- **Tier 1 canon** is the published campaign notes (listed in `.agents/context/tier1_sources.yml` and indexed in `.agents/context/catalog.json`). These notes are strong canon.
- **Tier 2 canon** is Project Memory, visible conversation, confirmed GM rulings recorded in `_gm-materials/rulings/` (compiled into `_gm-materials/.cache/tier2.json`), and archival session notes/prep in `_gm-materials/session-summaries/` and `_gm-materials/session-preps/`.
- **Tier 3 canon** is reference material (Pillar 3 commercial PDFs kept outside Git and Obsidian Sync) and structured digests in `_gm-materials/digests/` (indexed in `.agents/context/references.json`). It should be used as influence and possibility, not as automatic Charged canon.

### Context & Token Optimisation Policy

- Never read all markdown notes or large reference PDFs in bulk.
- Use the `lookup-context` skill or consult `.agents/context/catalog.json` first to locate relevant entities, locations, and factions before reading files.
- The catalogue is a navigation index, not a replacement for reading the note. Once located, open only the target file (using line-range reads where practical).
- For Tier 3 setting lore or procedures, consult `_gm-materials/digests/` via `.agents/context/references.json` before opening raw PDFs.
- Front-matter `hooks` field is deprecated and ignored across all agents and tooling. Do not add `hooks:` to new front matter.
- Regenerate the local Tier 1 catalogue cache with `bundle exec jekyll build` or `oude doctor --fix` (note `.agents/context/catalog.json` is an untracked, gitignored local cache).
- For heavy batch text processing, extraction, or local summarisation, offload to local Ollama (`qwen2.5:14b`) over `localhost:11434`, always enforcing British English in prompt instructions.

## Campaign Specification

### Campaign Pressures

- UVG-inspired later-earth caravan science-fantasy game: PCs leave civilisation to become rich, become useful, become infected, become owned, or become stranger.
- Recurring motifs: debt, permits, financiers, trade goods, cats, cat-lords, vome corruption, Long-Long-Ago ruins, ritualists, strange machinery, and impossible relics.
- Default social pressure: financiers and patrons make help expensive.
- Default travel pressure: the road offers profit, hunger, monsters, bad information, and radioactive wonder.
- Default technology pressure: oldtech and vomish systems are useful but invasive.
- Default social texture: trade, permits, coffee, cats, caste failure, debt contracts, strange professional skills, and merchant absurdity.
- Default metaphysics: the world is far after many old worlds and still full of machines that behave like spirits.

### Style & Tone

- Genre: Later-earth retro psychedelic science fantasy (Moebius, Miyazaki, Gene Wolfe, Jack Vance).
- Cadence: Wolfean anchor-and-veil cadence (concrete sensory anchors paired with philosophical detachment; 80/20 clarity-to-obscurity ratio). One sentence per line when practical.
- Vocabulary: Strange commerce, decadent bureaucracy, soft body horror, oldtech relics, absurd debt, broken futurity, beautiful ruins.

### Reference Material (for Deep Reviews & Lore)

- Root Path: Pillar 3 local PDF storage outside Git and Obsidian Sync; structured digests live under `_gm-materials/digests/` (anchored via `drive_dir: .` in `.agents/context/tier1_sources.yml`)
- Priority Sources:
  1. `UVG 2E - Ultraviolet Grasslands and the Black City - Digital Small 1.0.pdf` — primary setting voice.
  2. `2400_Xot_v1.2_singles.pdf` — 24XX mechanics layer.
  3. `Electric_Bastionland_v2.pdf` — debt framework, spark tables, ICI doctrine.
  4. `Synthetic_Dream_Machine_Eternal_Return_Key_BAREGHOST_EDITION.pdf` — mechanical voice.

### Calibration Examples

- Too flat: "The village is a place where retired caravan workers live. It has shops that sell used equipment."
- Too purple: "The village breathes with the dying exhalations of a thousand caravans, its market stalls dripping with the psychic residue of ten thousand journeys across the screaming wastes."
- In voice: "Village-camp of retired caravanserais that were not posh enough to retire in Violet City. It is a good place to trade for used caravan equipment and animals."
- Too flat: "The creature has many eyes and mouths and tries to eat her arm."
- In voice: "Shaggy opens its multitude of eyes and mouths within tongues within mouths within tongues. It tries to swallow her arm."

### Structural & Procedural Defaults

- Default Campaign Subfolder: `campaigns/UVG24XX/`
- Campaign Hub Page: `[index](../../directory/Atles/index.md)`
- Character Archetypes / Vocations: Redland bourgeoise mendicant healer, Wildfolk cult bio-mechanic, Financier from Banco de Aventuras, Caravaner, Porcelain agent.
- Session Prep Mode: Caravan Expedition / Overland Trail / Trade Skews
- VTT & Spatial Records: [Ultraviolet Grasslands Owlbear Rodeo map](https://www.owlbear.rodeo/room/S4p4WuPKKULl/charged)
- Session Prep Sourcebook Tables:
  - Hazards (Step 3): `uvg_2e_core.md` (*Luck of the Road* d20 table) + 24XX mechanics.
  - Encounters (Step 4): Small Tables framework + *The Metamorphica (Revised)* (`*After The Fall*` mutants, pp. 157–180).
  - Artefacts (Step 5): UVG relic tables + *The Metamorphica (Revised)* (`*Ficto-Technica*` generator, pp. 181–220) + Gene Wolfe four-phase naming protocol.
- PC Background Questions (add-character):
  1. `**Why are you on the road?**`
  2. `**What is your signature item?**`
  3. `**[Background Trait / Machine Interface / Star Sign / Family Connexion]:**`
  4. `**What disaster have you survived?**`
  5. Debt contract: `You have to repay € [Amount] to [Creditor / Patron] by the end of the caravan season.`

## Markdown And Obsidian Conventions

- Preserve YAML front matter.
- Use existing front matter patterns such as `layout`, `title`, `parent`, `nav_order`, `type`, `image`, and `images`.
- Use relative markdown links for internal links, usually including the `.md` filename when linking source notes.
- Preserve Dataview queries, especially when they are inside Jekyll comments.
- Preserve Liquid includes such as `{% include header_directories.md %}` and gallery includes.
- Do not convert working Obsidian/Jekyll patterns into another linking style without being asked.
- Keep filenames and folder naming consistent with nearby files.

## Jekyll Commands

Run from the repo root.

Install dependencies:

```sh
bundle install
```

Build the site:

```sh
bundle exec jekyll build
```

Serve locally (this automatically extracts data using the `oude-mechanismen` RubyGem `data_extractor.rb`):

```sh
bundle exec jekyll serve --trace
```

## Development Notes

- Respect the pinned versions in `Gemfile` and `Gemfile.lock`.
- If adding a Jekyll plugin, update both `Gemfile` and `_config.yml`.
- Keep GitHub Pages compatibility in mind.
- Do not make broad theme or layout changes unless the user asks.
- When changing includes or Sass, check the site with `bundle exec jekyll build`.

## Agent Behaviour

- Be conservative with campaign continuity.
- Prefer small, focused edits.
- Preserve the dual use of the repo: it must remain pleasant in Obsidian and buildable as a website.
- If a request touches prose and mechanics, maintain both flavour and table usability.
- When connecting entities (PCs, NPCs, factions, or locations), always ask the user for the specific relationship type or reason and whether the link should be bidirectional, rather than assuming or inventing the nature of the connection.
- **Pull Request & Branch Protection:** Direct commits and pushes to `main` are strictly prohibited. All changes must arrive via dedicated feature branches (`<handle>/<feature>`) and Pull Requests.
- **Branch Lifecycle:** Feature branches must be deleted immediately after their corresponding Pull Request is merged or closed. Never retain merged remote or local feature branches.
