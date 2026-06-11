# Research: sources/bpf-next/rust/bindings/lib.rs

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/bindings/lib.rs`
Purpose: `no_std` Rust crate exposing generated C bindings and helper wrappers.

Important symbols/configuration: `bindings_raw`, `bindings_helper`, `pub use bindings_raw::*`, `compat_ptr_ioctl`; feature gate `#![feature(cfi_encoding)]`; local aliases for blocklisted kernel integer types; unsafe `Zeroable` impl for `__BindgenBitfieldUnit`.

Dependencies/integration: Includes generated files from `$(OBJTREE)/rust/bindings/`; depends on `pin_init` traits and on helper bindings emitted from `helpers.c`. Serves as the low-level bridge used by higher-level `kernel` abstractions.

Risks: Very permissive lint suppression reflects intentionally ugly generated code; direct use bypasses safer wrappers. Generated-item drift can break consumers at compile time or, worse, through ABI mismatches.

Study notes: The two-module structure matters: `bindings_raw` owns the raw bindgen output, `bindings_helper` overlays callable helper functions. `compat_ptr_ioctl` shows the pattern for config-shaped Rust APIs.
