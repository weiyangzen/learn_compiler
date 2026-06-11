# Research: sources/bpf-next/rust/macros/vtable.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/macros/vtable.rs`
`#[vtable]` augments traits and impls with `USE_VTABLE_ATTR` and per-method `HAS_*` constants, copying `#[cfg]` attributes so C vtable generation can distinguish overridden methods. It depends on `syn` plus `helpers::gather_cfg_attrs`; integration role is trait metadata for Rust-for-Linux vtable shims, with risk that it only tracks method presence/override status and does not validate broader semantic expectations of optional C vtable methods.
