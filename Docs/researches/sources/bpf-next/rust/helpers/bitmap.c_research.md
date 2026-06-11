# Research: sources/bpf-next/rust/helpers/bitmap.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/bitmap.c`
Purpose: Exposes `bitmap_copy_and_extend` to Rust.

Important symbols/configuration: `rust_helper_bitmap_copy_and_extend`.

Dependencies/integration: Thin wrapper over `linux/bitmap.h`.

Risks: Caller must size destination and bit counts correctly; helper adds no validation.

Study notes: Single-purpose bridge for a macro/static-inline style bitmap API.
