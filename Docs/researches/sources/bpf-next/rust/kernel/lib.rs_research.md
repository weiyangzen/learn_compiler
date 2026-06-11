# Research: sources/bpf-next/rust/kernel/lib.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/lib.rs`
- Purpose: crate root for the Rust kernel support library; defines feature gates, exports modules, core traits (`Module`, `InPlaceModule`, `ModuleMetadata`), `ThisModule`, panic handling, and utility macros like `container_of!` and `asm!`.
- Important symbols/config: many submodules are `CONFIG_*`-gated; `compile_error!` enforces `CONFIG_RUST`; `panic` calls `BUG()` outside `testlib`; `file_from_location` selects among compiler-dependent APIs with `CONFIG_RUSTC_HAS_FILE_*`.
- Dependencies/integration: this is the top-level integration surface for Rust-in-kernel code, re-exporting `bindings`, `macros`, `uapi`, `ffi`, and all wrapped subsystems.
- Risks/study notes: unstable feature usage is explicit and central to the crate’s build contract; `container_of!` is safe only when both pointers stay within one allocation; `InPlaceModule` converts a `Module` impl into pin-init by writing directly into a provided slot.
