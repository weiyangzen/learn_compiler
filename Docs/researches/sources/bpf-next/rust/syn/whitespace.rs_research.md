# Research: sources/bpf-next/rust/syn/whitespace.rs

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/rust/syn/whitespace.rs`
Implements `skip(&str) -> &str`, a small lexer helper that strips spaces plus non-doc comments while deliberately keeping doc comments (`///`, `//!`, `/**`, `/*!`) significant. It also recognizes nested block comments and Rust-specific Unicode whitespace marks via `is_whitespace`. This is low-level parsing support with no external dependencies beyond `str` primitives. Risks are all lexical edge cases: malformed unterminated block comments return the remaining slice, and doc-comment exceptions are policy encoded here, so any parser using it inherits those exact semantics.
