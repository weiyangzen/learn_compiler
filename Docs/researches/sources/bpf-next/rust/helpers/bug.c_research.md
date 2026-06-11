# Research: sources/bpf-next/rust/helpers/bug.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/bug.c`
Purpose: Rust access to fatal/assertion-like kernel macros.

Important symbols/configuration: `rust_helper_BUG`, `rust_helper_WARN_ON`.

Dependencies/integration: Wraps `linux/bug.h` macros.

Risks: Directly exposes kernel crash/reporting primitives. Rust abstractions should tightly control use.

Study notes: Small file, but safety expectations are social rather than enforced.
