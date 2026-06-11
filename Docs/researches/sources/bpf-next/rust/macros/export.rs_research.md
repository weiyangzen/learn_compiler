# Research: sources/bpf-next/rust/macros/export.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/macros/export.rs`
Attribute macro that emits a compile-time type check against `::kernel::bindings::<name>` and adds `#[no_mangle]` to the function. Its integration point is Rust-to-C symbol export through bindgen-declared headers; main risk is that correctness depends on the header/bindgen declaration existing and matching exactly.
