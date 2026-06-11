# Research: sources/bpf-next/rust/macros/concat_idents.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/macros/concat_idents.rs`
Tiny proc-macro parser for `ident, ident` that returns one concatenated `Ident` with the second identifier’s span. It depends only on `syn`/`proc_macro2`; integration role is simple identifier synthesis for other macros, with minimal validation beyond parse shape.
