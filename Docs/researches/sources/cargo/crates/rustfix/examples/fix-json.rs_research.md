# Research: sources/cargo/crates/rustfix/examples/fix-json.rs

## Purpose
Provides a minimal example binary showing how to consume rustc JSON diagnostics and apply `rustfix` edits back to source files on disk. It is effectively a reference implementation for multi-file suggestion application.

## Important APIs/Data Structures
The example uses `rustfix::get_suggestions_from_json`, `rustfix::Filter::Everything`, and `rustfix::CodeFix`. It groups `Suggestion` values by the first replacement's `snippet.file_name` in a `HashMap<String, Vec<Suggestion>>`.

## Control Flow
`main` reads diagnostics either from a named file or stdin when passed `--`, parses suggestions, buckets them by source filename, reads each source file, applies suggestions in reverse order, prints per-file failures to stderr, and writes the finished text back to disk.

## Dependencies
Uses `anyhow::Error` for top-level error propagation, standard I/O/fs APIs, and the `rustfix` library. It also depends implicitly on the `Suggestion` layout defined by `rustfix`, especially the assumption that each suggestion has at least one solution and replacement.

## Integration Points
Demonstrates how external tools can sit on top of the `rustfix` library without reimplementing JSON parsing or replacement logic. It bridges compiler diagnostics to persistent file edits, which the library itself intentionally avoids doing.

## Risks
The grouping logic looks only at `suggestion.solutions[0].replacements[0]`, so malformed or unusual suggestions could panic or misbucket multi-file suggestions. It also applies all suggestions with `Filter::Everything`, which may include non-machine-applicable edits that need human review.

## Test/Build Signals
This file is an example, not a test. Its main validation signal is that it compiles against the public `rustfix` API and exercises the end-to-end flow the crate-level documentation describes.
