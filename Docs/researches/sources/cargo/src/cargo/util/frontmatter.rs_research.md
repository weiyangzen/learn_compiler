# Research: sources/cargo/src/cargo/util/frontmatter.rs

## Purpose
This file parses Cargo script frontmatter embedded at the top of Rust source files. It identifies optional shebangs, frontmatter fences, infostrings, TOML content spans, and the remaining Rust source content while preserving source locations for diagnostics.

## Important APIs/Data Structures
- `ScriptSource<'s>` stores span ranges for `shebang`, `open`, `info`, `frontmatter`, `close`, and trailing `content`.
- `ScriptSource::parse` is the main parser and `*_span` / accessor methods expose the parsed structure.
- `strip_shebang` and `strip_ws_lines` are low-level pre-parsing helpers.
- `FrontmatterError { message, primary_span, visible_spans }` carries precise source-local diagnostics.

## Control Flow
- Parsing begins by recording the full source, then optionally consuming a shebang and leading whitespace-only lines.
- The parser requires an opening fence of at least three `-` characters, optionally followed by an infostring on the same line.
- It searches for a closing fence with matching length, rejects mismatched lengths or extra trailing characters, and records the frontmatter and content spans.
- After a successful close, it checks for a second frontmatter block and rejects multiple frontmatters.
- Errors preserve both a primary span and extra visible spans so callers can highlight the opening or closing fence that caused the problem.

## Dependencies
- Uses `winnow` locating slices to compute byte offsets without building a full parser AST.
- Only depends on standard formatting/error traits outside of span logic.

## Integration Points
- `toml/embedded.rs` consumes `ScriptSource` to expand embedded manifests while preserving line numbers.
- The accessor-heavy design suggests other callers can perform source slicing without reparsing the raw text.

## Risks
- Span math is byte-oriented, so callers need to treat spans as UTF-8 byte ranges, not character indices.
- The module intentionally supports only one frontmatter block.
- Fence rules are strict: exact dash counts must match, and unexpected text after the close is rejected.
- The parser caps opening fence length at 255 dashes.

## Test/Build Signals
This file has an extensive local test block covering successful splits and many malformed cases, including missing closes, mismatched fence lengths, shebang handling, and duplicate frontmatter detection.
