## `sources/llvm-project/clang/www/analyzer/potential_checkers.html`
- Purpose: static analyzer wishlist page listing proposed checker ideas, grouped by domain (`memory`, `exceptions`, `undefined behavior`, `WinAPI`, `optimization`, etc.), with example code and occasional progress links.
- Important structure/config: uses tables with `checkers` styling, `namedescr` / `example` / `progress` columns, and many `div.expandable` blocks that are meant to be clipped/expanded by JS. The page calls `initExpandCollapse()` from `body onload`.
- Dependencies / integration: depends on `content.css`, `menu.css`, `scripts/expandcollapse.js`, `scripts/menu.js`, SSI include `menu.html.incl`, and image assets indirectly through the expander script. Content links out to LLVM reviews, bug tracker entries, CWE pages, and standards references.
- Risks / study notes: this is documentation/backlog, not executable analyzer logic. The checker namespace names and notes about existing checks are manually curated, so drift from actual analyzer implementation is a maintenance risk. The page is also JS-enhanced rather than JS-generated; without the expander script, long examples simply render inline.

## `sources/llvm-project/clang/www/analyzer/release_notes.html`
- Purpose: chronological release notes for downloadable `checker-XXX` analyzer builds, documenting user-visible checker additions, defaults, platform requirements, and `scan-build` flags.
- Important structure/config: each release uses an anchored `<h4 id="checker_NNN">`, followed by build date, optional download link, and a freeform highlights list. The content captures feature timelines such as new checkers, improved C++/ObjC analysis, and analyzer packaging changes.
- Dependencies / integration: depends on `menu.css`, `content.css`, `scripts/menu.js`, and SSI menu include. The page links to local downloads and some external resources.
- Risks / study notes: the file is hand-authored historical documentation with inconsistent HTML hygiene in places (mixed `<br>`/`</br>`, uneven list nesting/closing), so it is best treated as archival reference rather than machine-friendly source. It is useful for studying when analyzer capabilities became available, especially defaults vs opt-in checkers.

## `sources/llvm-project/clang/www/analyzer/scan-build.html`
- Purpose: deprecation/redirect stub for moved `scan-build` documentation.
- Important structure/config: uses three redirect mechanisms at once: canonical link, `meta http-equiv="refresh"`, and inline JS `window.location=...`; it also shows a visible deprecation warning that mentions removal in release `21.0`.
- Dependencies / integration: depends on `content.css`, `menu.css`, `scripts/menu.js`, and SSI menu include, though the redirect means users usually leave immediately.
- Risks / study notes: content is intentionally minimal and not the real documentation source anymore. The redundant redirect strategy improves compatibility but means any in-page JS/menu behavior is effectively irrelevant.

## `sources/llvm-project/clang/www/analyzer/scripts/expandcollapse.js`
- Purpose: client-side UI helper that clips tall table-cell content and adds expand/collapse controls for analyzer docs pages with long examples.
- Important symbols/configuration: globals `CLIP_HEIGHT`, `EXPANDER_HEIGHT`, `imgPath`, and `CellsInfo`; functions `getCellIdx()`, `getCellInfo()`, `initExpandCollapse()`, `isElemTopVisible()`, and `expandCollapse()`. Grouping is row-based: all expandable cells in the same table row share height changes.
- Dependencies / integration: expects HTML with table rows containing `div.expandable` content and image assets under `./images/expandcollapse/`. `potential_checkers.html` explicitly initializes it via `body onload`.
- Risks / study notes: this is old DOM code with inline style mutation, `with (...)` usage, `innerHTML` rewrites, and browser-era hacks noted for Opera/IE. Rewriting `innerHTML` destroys any child listeners/state, hard-coded pixel heights make layout brittle, and the code assumes stable ID conventions (`identifier_group_cell`) plus static page content.

## `sources/llvm-project/clang/www/analyzer/scripts/menu.js`
- Purpose: adds hover behavior to navigation menu list items.
- Important symbols/configuration: single `startList` function finds element `nav`, iterates direct `LI` children, and toggles `" over"` in `className` on mouse enter/leave. It assigns `window.onload = startList`.
- Dependencies / integration: relies on SSI-provided menu markup exposing `id="nav"` and CSS rules keyed off the `over` class. The `document.all && document.getElementById` gate shows this was written for legacy IE-era compatibility.
- Risks / study notes: variables like `navRoot`, `i`, and `node` are implicitly global because `var` is omitted. Assigning `window.onload` can clobber other load handlers from scripts loaded later, so integration is fragile. If `nav` is absent, `navRoot.childNodes` will throw.

## `sources/llvm-project/clang/www/analyzer/xcode.html`
- Purpose: deprecation/redirect stub for moved Xcode analyzer documentation.
- Important structure/config: mirrors `scan-build.html` with canonical URL, meta refresh, inline JS redirect, visible deprecation notice, and fallback link to the new docs.
- Dependencies / integration: depends on `content.css`, `menu.css`, `scripts/menu.js`, and SSI menu include, but the redirect is the real behavior.
- Risks / study notes: this page is only a compatibility bridge. Like `scan-build.html`, the duplicated redirect methods are deliberate for broad browser behavior, but the file should not be treated as authoritative documentation going forward.

## `sources/llvm-project/clang/www/builtins.py`
- Purpose: in-place source rewriting script that replaces many x86 builtin spellings (`__builtin_ia32_*`) with Intel intrinsic names (`_mm_*`) when Clang does not implement the builtin directly.
- Important symbols/configuration: `repl_map` is the core mapping table; `unhandled` lists ambiguous cases that only emit diagnostics; `report_repl()` and `report_cant()` print filename/line-number messages to `stderr`. Processing uses `fileinput.input(inplace=1)` and writes transformed lines to `stdout`.
- Dependencies / integration: pure Python stdlib (`sys`, `fileinput`). It is a repo utility script rather than website runtime code, and it operates by textual substitution on files passed via CLI/stdin semantics.
- Risks / study notes: replacement is substring-based, not token-aware, so it can alter comments/strings or partial matches. `err` is never updated, so “too many replacements” cases do not cause a failing exit status. Because edits are in-place, misuse can overwrite files directly. The script is best understood as a bulk migration helper, not a robust parser-driven refactoring tool.

## `sources/llvm-project/clang/www/c_dr_status.html`
- Purpose: large manually maintained status matrix for C defect report support in Clang, spanning C89 through C17 DRs.
- Important structure/config: inline CSS classes encode support state (`none`, `partial`, `unreleased`, `full`, `na`, `unknown`, `open`), row IDs support deep-linking, and `tr:target` highlights a selected DR. Some cells use `<details><summary>` to explain partial support.
- Dependencies / integration: depends on `menu.css`, `content.css`, SSI menu include, and many external WG14 DR links plus the LLVM GitHub issue tracker. The page is self-contained HTML data rather than generated from a schema in the visible source.
- Risks / study notes: the table is extensive and fully hardcoded, so consistency/staleness are the main risks. The content distinguishes compiler support from library `N/A` cases and sometimes notes versioned availability (`Clang 3.8`, `Clang 3.6`), which makes it a useful conformance reference. Inline CSS includes a `//`-style commented line, which is not valid CSS syntax and signals hand-edited legacy markup.
