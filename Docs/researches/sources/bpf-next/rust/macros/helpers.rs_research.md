# Research: sources/bpf-next/rust/macros/helpers.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/macros/helpers.rs`
Shared helpers for proc-macros: `AsciiLitStr` enforces ASCII-only literals, `file()` abstracts rustc span-file API differences, and `gather_cfg_attrs()` filters `#[cfg]` attributes. It is glue used by module/kunit/vtable macros; main study note is the conditional use of `proc_macro::Span::source_file()` vs `file()` behind `CONFIG_RUSTC_HAS_SPAN_FILE`.
