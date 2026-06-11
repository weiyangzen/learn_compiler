# Research: sources/bpf-next/rust/exports.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/exports.c`
Purpose: C shim that exports Rust-generated symbols to loadable modules using normal kernel `EXPORT_SYMBOL_GPL` machinery.

Important symbols/configuration: `EXPORT_SYMBOL_RUST_GPL`, includes generated export headers, conditionally exports `rust_build_error` under `CONFIG_RUST_BUILD_ASSERT_ALLOW`, omits helper exports when `CONFIG_RUST_INLINE_HELPERS`.

Dependencies/integration: Consumes generated headers from the Rust build and relies on Rust v0 symbol mangling to make C identifiers legal.

Risks: Export surface is broad and GPL-only by design. Mismatch between generated headers and linked objects would cause missing or stale exports.

Study notes: This file exists because Rust does not directly reproduce kernel export-macro logic. It is small but central to Rust module ABI.
