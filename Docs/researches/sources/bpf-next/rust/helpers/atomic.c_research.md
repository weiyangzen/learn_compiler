# Research: sources/bpf-next/rust/helpers/atomic.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/atomic.c`
Purpose: Generated wrappers exposing `atomic_t` and `atomic64_t` APIs to Rust as callable functions.

Important symbols/configuration: Large family of `rust_helper_atomic_*` and `rust_helper_atomic64_*` functions covering read/set/RMW/ordering variants; marked generated and included into `helpers.c`.

Dependencies/integration: Wraps `linux/atomic.h` APIs so bindgen can expose stable callable symbols instead of macros/inlines.

Risks: Very wide API surface; ordering suffixes must match kernel semantics exactly. Because it is generated, regeneration drift matters more than manual edits.

Study notes: Treat this as a coverage matrix of integer atomics and memory-order variants. Names mirror kernel atomic API closely.
