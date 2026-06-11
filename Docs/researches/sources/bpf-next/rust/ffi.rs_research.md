# Research: sources/bpf-next/rust/ffi.rs

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/ffi.rs`
Purpose: Defines Rust aliases for kernel C primitive/FFI types.

Important symbols/configuration: `alias!` macro, `c_char = u8`, `c_long = isize`, `c_ulong = usize`, and re-exports `c_void`/`CStr`.

Dependencies/integration: Used by low-level Rust crates (`bindings`, `kernel`) instead of `core::ffi` because kernel ABI differs from platform defaults.

Risks: Any wrong alias here is systemic ABI breakage. The size assertions only check width equality with `core::ffi`, not semantic calling-convention differences beyond what the mapping already assumes.

Study notes: `c_char` being always unsigned is a kernel-specific divergence worth remembering. This crate is foundational for every extern C signature.
