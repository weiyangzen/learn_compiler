# Research: sources/bpf-next/rust/build_error.rs

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/build_error.rs`
Purpose: Tiny crate providing `rust_build_error`, a const function that always panics to force compile-time or build-time failure.

Important symbols/configuration: `build_error`, annotated with `#[inline(never)]`, `#[cold]`, `#[export_name = "rust_build_error"]`, `#[track_caller]`.

Dependencies/integration: Used by `build_assert!`-style infrastructure from the kernel Rust side; exported conditionally for modules via `exports.c` and `CONFIG_RUST_BUILD_ASSERT_ALLOW`.

Risks: Semantics depend on optimizer/const-eval behavior; that is intentional but subtle. The stable exported symbol name is ABI-relevant for out-of-line call sites.

Study notes: It is intentionally minimal. The interesting part is not logic, but how build-time enforcement is implemented through a panic-only const fn.
