# Research: sources/cargo/crates/mdman/src/format/md.rs

## Purpose
Provides the markdown-preserving formatter variant, mainly used to expand `mdman` templates and rewrite man-page references into HTML-friendly markdown links.

## Important APIs/data structures
- `MdFormatter { man_map }`: stores `(name, section) -> URL` mappings for cross-page links.
- Private helpers: `render_html` renders markdown fragments to HTML; `trim_tags` strips tags from rendered option labels.
- `Formatter` impl customizes option block rendering and `{{man}}` linkification.

## Control flow
- `render` is intentionally simple: normalize CRLF to LF and return the markdown unchanged.
- `render_option`:
  - renders each option term fragment to HTML,
  - removes surrounding `<p>` and inner tags for anchor-id generation,
  - emits `<dt>/<dd>` HTML suitable for downstream markdown/HTML output.
- `linkify_man_to_md` looks up explicit URLs in `man_map` or falls back to `<name>.html`.

## Dependencies
- Internal: `crate::ManMap`, `crate::util::unwrap`.
- External: `anyhow`, `pulldown-cmark`.
- Std formatting utilities.

## Integration points
- Used by `mdman::convert` for `Format::Md`.
- Works with `hbs` option/man helpers to produce linkable HTML description lists inside otherwise plain markdown.

## Risks
- `trim_tags` is intentionally hacky and panics on nested tags or nested character references.
- Anchor IDs are derived from rendered HTML text, so formatting changes can alter generated fragment identifiers.
- Markdown output is not reflowed or normalized beyond newline conversion.

## Test/build signals
- Snapshot compare tests for `links`, `options`, and `vars` cover its observable output paths.
