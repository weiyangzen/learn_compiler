# Research: sources/bpf-next/rust/kernel/prelude.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/prelude.rs`
- Purpose: convenience re-export module for common Rust-for-Linux items.
- Important symbols: core size/alignment and `Pin`, FFI integer/C-string types, proc macros (`module`, `vtable`, `fmt`, etc.), pin-init traits/types, allocator/container types, assertion/logging macros, error/result aliases, `UserPtr`, and `ThisModule`.
- Dependencies/integration: this is a dependency concentrator; other modules can `use kernel::prelude::*` and avoid repetitive imports.
- Risks: broad preludes improve ergonomics but can obscure where items originate and can increase accidental namespace collisions; several files in this subset depend on it heavily.
- Study notes: `#[doc(no_inline)]` is used so rustdoc points back to real source modules rather than flattening everything into the prelude page.
