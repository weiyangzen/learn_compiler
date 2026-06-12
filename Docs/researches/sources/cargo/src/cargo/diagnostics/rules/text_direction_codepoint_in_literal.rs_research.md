# Research: sources/cargo/src/cargo/diagnostics/rules/text_direction_codepoint_in_literal.rs

## Purpose
This correctness lint detects bidirectional Unicode control codepoints inside manifest literals and simple keys, and suggests escaping them so they stay visible in source.

## Important APIs/Data Structures
- Static `LINT` metadata mirrors the comment rule but targets literals.
- `UNICODE_BIDI_CODEPOINTS` maps each dangerous character to its escaped `\\u{...}` form.
- `BiDiEvent` and `BiDiCollector` pair parser tokens with the bidi spans they cover.
- The implementation also uses `toml_writer` builders to reconstruct safe replacements for keys and string values.

## Control Flow
The rule first performs a cheap raw scan for bidi codepoints, then lexes/parses the manifest with `toml_parser`. The custom event receiver records `SimpleKey` and `Scalar` tokens that overlap those bytes. For each hit, the rule emits a primary diagnostic on the literal token and then attempts to decode and rebuild the token into a patched representation where hidden control characters are replaced with explicit escapes. The first emitted report also includes the lint-source note.

## Dependencies
Key dependencies are `toml_parser` for lexical spans, `toml_writer` for reconstructing TOML-safe escaped replacements, and cargo-util-terminal reporting primitives for snippets and fix-it patches.

## Integration Points
This pairs with `text_direction_codepoint_in_comment.rs` to cover the two main Trojan Source vectors in manifests. It plugs into `PARSE_PASS_RULES` as a manifest lint and therefore runs early during diagnostics.

## Risks
The fix generation is more complex than the comment rule because it decodes and re-encodes TOML syntax while preserving the right string form. Any mismatch between parser encoding kinds and writer output could produce invalid or surprising suggestions. Because the lint can hard-fail parsing, this complexity is high-impact.

## Test/Build Signals
No local tests are shown. Practical confidence depends on diagnostics tests that assert both detection and the suggested escaped replacement for different TOML string/key encodings.
