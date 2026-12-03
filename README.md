# Element Hider

**Element Hider is a Chrome extension that lets you permanently hide annoying banners, overlays, sidebars, and clutter on any website with a single right-click or custom CSS rules.**

Websites are full of sticky headers, newsletter popups, promo banners, and distracting widgets that come back every time you reload. Element Hider lets you zap any element right from the context menu — with instant undo — and remembers your clean layout per domain across every visit.

---

## Why Element Hider?

- **Distracting page clutter ruins reading and focus** — sticky banners, cookie overlays, and side widgets crowd out the content you actually want.
- **DevTools edits disappear on reload** — deleting a node in Inspect Element only lasts until you refresh the page.
- **Modern web apps hide UI inside Shadow DOM and dynamic components** — basic cosmetic blockers often fail to re-apply rules when content loads dynamically.
- **Element Hider makes cleanup permanent and effortless** — hide elements in one right-click, undo mistakes immediately, or craft precision CSS rules per domain.

---

## Key Features

- **One-Click Right-Click Hiding** — Right-click any unwanted element on a page and select **Hide Element** to remove it immediately and save the rule for that domain.
- **Smart Selector Generation** — Automatically builds resilient CSS selectors prioritizing `id`, `data-qa`, `data-testid`, `aria-label`, and clean class names over brittle paths.
- **Instant Undo Toast** — Every hidden element triggers a subtle dark notification banner with one-click **Undo** and quick access to the Options page.
- **Shadow DOM & Dynamic Page Support** — Injects rules at `document_start`, pierces open Shadow DOM trees, and watches dynamic DOM mutations so hidden clutter never flickers back.
- **Full Per-Domain CSS Editor** — Open the Options page to inspect, edit, or author custom CSS rules (including `:has()` selectors and visual tweaks) grouped cleanly by domain.
- **JSON Backup & Restore** — Export all your domain rules to a JSON backup and import them on another browser or device anytime.

---

## How It Works

1. **Right-Click Any Clutter** — Right-click a banner, overlay, or widget on any webpage and choose **Hide Element**.
2. **Instant Removal & Undo** — Element Hider generates a clean CSS rule, hides the element right away, and shows a quick **Undo** toast in case you clicked the wrong element.
3. **Automatic Persistence** — Rules are saved per domain and injected automatically before the page finishes painting on every future visit.
4. **Fine-Tune in Options** — Click the toolbar icon anytime to open the dark-themed CSS editor, tweak rules, clear a domain, or export a JSON backup.

---

## Privacy & Security

- **100% Local Rule Storage** — All hidden-element rules are stored locally in Chrome storage with zero cloud sync or external servers.
- **Zero Telemetry** — No analytics, no tracking scripts, and no external network requests.
- **Minimal Permissions** — Only uses `storage`, `contextMenus`, and `tabs` to apply your rules and list open tabs in the rule editor.
- **Open Source** — Licensed under GPL-3.0 for full transparency.

---

## How It Compares

| Capability | Browser DevTools / Basic Hiders | Element Hider |
|---|---|---|
| **Persistence Across Reloads** | Lost on page refresh in DevTools | Saved per domain and injected at `document_start` |
| **Shadow DOM & Dynamic Apps** | Often missed by simple page stylesheets | Automatically injects into open Shadow DOM & dynamic mutations |
| **Mistake Recovery** | Hard to undo without hunting through settings | Instant on-page **Undo** toast after every hide |
| **Power-User Control** | Hide-only with rigid selectors | Full per-domain CSS editor + JSON backup/restore |

---

## Installation

1. Clone or download this repository.
2. Open Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the root folder of this project.

## Managing Hidden Elements

1. Click the **Element Hider** toolbar icon (or **View Options Page** in the undo toast) to open the Options dashboard.
2. Select an open tab's domain or enter a custom domain to add or edit CSS rules directly.
3. Delete individual rules or use **Clear All** for a domain to reset a site's layout, and use **Export Backup (JSON)** / **Import Backup** to back up your rules.

## Selector Tips

- **Prefer stable attributes** like `[data-testid="..."]`, `[data-qa="..."]`, or `[aria-label="..."]` when authoring custom rules.
- **Avoid generated framework attributes** (such as `_ngcontent-...`) that change between builds.
- **Use `:has()`** to hide a parent container only when it contains a specific child element.

## Build

Package a release zip with:

```powershell
.\.build.ps1
```

## License

Licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for details.
