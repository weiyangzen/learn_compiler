# Research: sources/cargo/crates/mdman/src/lib.rs

## Purpose
Acts as the library façade for `mdman`: selects formatter backends, expands templates, constructs markdown parsers with Cargo-specific options, joins relative URLs, and extracts manual sections from source files.

## Important APIs/data structures
- Type aliases: `ManMap`, `Section`.
- `Format` enum with variants `Man`, `Md`, `Text` and `extension(section)`.
- Main APIs: `convert`, `md_parser`, `extract_section`.
- Internal modules: `format`, `hbs`, `util`.

## Control flow
- `convert` chooses a formatter, expands the Handlebars template, normalizes newlines, and asks the formatter to render the expanded markdown.
- `md_parser` configures `pulldown-cmark` options for tables, footnotes, strikethrough, and smart punctuation, then wraps the offset iterator to rewrite non-email links via `join_url`.
- `join_url` returns unchanged destinations for absolute URLs or anchors, otherwise joins relative paths against an optional base URL and panics on invalid joins.
- `extract_section` opens the file, reads the first line, requires an H1 heading, and parses `name(section)` via `util::parse_name_and_section`.

## Dependencies
- Internal: `format::Formatter`, `hbs`, `util`.
- External: `anyhow`, `pulldown-cmark`, `url`.
- Std: file I/O, ranges, collections.

## Integration points
- `main.rs` uses `extract_section` and `convert`.
- Formatter backends depend on `md_parser` to get consistent event streams.
- Tests indirectly cover parser options, URL joining, and section extraction through end-to-end conversion.

## Risks
- `join_url` panics rather than returning an error when relative URL joining fails.
- `extract_section` assumes the first line is the canonical heading and rejects any preamble.
- Parser configuration enables markdown features even if individual formatters do not fully support them.

## Test/build signals
- End-to-end compare and invalid tests exercise this file's public API heavily.
