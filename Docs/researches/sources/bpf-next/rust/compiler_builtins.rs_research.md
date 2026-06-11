# Research: sources/bpf-next/rust/compiler_builtins.rs

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/compiler_builtins.rs`
Purpose: Replaces a narrow subset of Rust `compiler_builtins` with panic stubs so unsupported float/128-bit operations fail loudly.

Important symbols/configuration: `define_panicking_intrinsics!`; exported `__rust*` intrinsic names for float, `i128`, `u128`, and ARM EABI helpers. Uses `#![feature(compiler_builtins)]`, `#![compiler_builtins]`, `#![no_builtins]`.

Dependencies/integration: Tied directly to `redirect-intrinsics` in `rust/Makefile`, which rewrites references from `core.o` to these `__rust...` symbols.

Risks: If Rust code or `core` unexpectedly depends on these operations at runtime, the kernel will panic. Symbol list must stay synchronized with the Makefile, or unresolved/misrouted intrinsics can appear.

Study notes: This is a defensive compatibility shim, not a real implementation. The comment about upstreaming feature gates to `core` explains why these stubs exist.
