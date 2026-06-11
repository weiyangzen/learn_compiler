# Research: sources/bpf-next/arch/sh/include/uapi/asm/swab.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/uapi/asm/swab.h`
Optimized byte-swap primitives using SH assembly (`swap.b`, `swap.w`) for 16/32-bit and a composed 64-bit helper. It overrides generic swab hooks via `#define __arch_swab*`; correctness depends on the SH instruction semantics and endian-neutral inline assembly behavior.
