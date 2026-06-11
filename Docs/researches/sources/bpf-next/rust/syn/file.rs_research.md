# Research: sources/bpf-next/rust/syn/file.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/file.rs`
- Purpose: AST representation of a complete Rust source file via `File { shebang, attrs, items }`.
- Important symbols: `File` stores inner attributes and top-level items; parsing fills `shebang: None` here and loops until stream exhaustion; printing emits inner attrs then items.
- Dependencies/configuration: depends on `Attribute` and `Item`; gated as `full` for the AST type and `parsing`/`printing` for impls.
- Integration role: top-level parse target for `parse_file`, complementing `DeriveInput` for macro-oriented item parsing.
- Risks: this parser does not itself handle shebang capture, so callers relying on `shebang` need an outer entry point that populates it; printing omits shebang entirely in this file.
- Study notes: inner attributes are parsed before any items, matching crate/module-level Rust syntax.
