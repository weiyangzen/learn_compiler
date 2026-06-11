# Research: sources/bpf-next/rust/uapi/lib.rs

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/rust/uapi/lib.rs`
Crate root for generated Rust UAPI bindings: `#![no_std]`, broad lint suppressions for bindgen output, `#![feature(cfi_encoding)]`, and manual aliases for blocklisted kernel scalar types before `include!` of `uapi_generated.rs` from `OBJTREE`. It depends on build-time bindgen output and `pin_init::MaybeZeroable`, so the ABI surface is mostly external to this file. Integration-wise this is the stable Rust-side entry point for kernel/userspace UAPI constants, structs, and declarations. Risks are build-environment sensitivity (`OBJTREE`, generated file presence, rustc feature availability) and the fact that almost all safety/style checks are intentionally relaxed.
