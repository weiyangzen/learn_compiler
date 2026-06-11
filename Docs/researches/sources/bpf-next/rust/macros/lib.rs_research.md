# Research: sources/bpf-next/rust/macros/lib.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/macros/lib.rs`
Top-level proc-macro crate entrypoint exporting `module`, `vtable`, `export`, `fmt`, `concat_idents`, `paste`, and `kunit_tests`, with feature gates tied to compiler capability detection. It integrates all macro submodules into Rust-for-Linux build flow; main risks are compiler-version/config coupling (`extract_if`, span APIs) and the fact that most functionality is ABI/build-system sensitive rather than purely syntactic.
