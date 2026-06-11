# Research: sources/bpf-next/rust/helpers/auxiliary.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/auxiliary.c`
Purpose: Rust-callable wrappers for auxiliary bus device teardown helpers.

Important symbols/configuration: `rust_helper_auxiliary_device_uninit`, `rust_helper_auxiliary_device_delete`.

Dependencies/integration: Thin wrappers over `linux/auxiliary_bus.h`; exposed through generated helper bindings.

Risks: Lifecycle-sensitive APIs; misuse from Rust can double-delete or operate after registration state changes.

Study notes: Minimal file; the important context is that Rust needs callable symbols for otherwise inline-ish C APIs.
