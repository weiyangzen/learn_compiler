# Research: sources/bpf-next/rust/kernel/fmt.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/fmt.rs`
- Purpose: kernel-facing formatting shim that extends formatting support to foreign types without requiring direct `core::fmt::Display` impls.
- Important symbols: reexports of `core::fmt`; `Adapter<T>`; custom `fmt::Display` trait; forwarding macros `impl_fmt_adapter_forward!` and `impl_display_forward!`.
- Dependencies/integration: used with the kernel `fmt!` macro/prelude so Rust kernel code can format types that only implement the custom trait.
- Risks/study notes: this deliberately splits from standard `Display`; when reading call sites, distinguish `kernel::fmt::Display` implementations from ordinary `core::fmt::Display`.
