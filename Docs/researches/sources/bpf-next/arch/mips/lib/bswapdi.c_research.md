# Research: sources/bpf-next/arch/mips/lib/bswapdi.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/bswapdi.c`
Purpose: libgcc-style 64-bit byte-swap helper.

Important symbols/configuration: `__bswapdi2()` returns `___constant_swab64(u)` and is exported.

Dependencies/integration: satisfies compiler-generated helper calls.

Risks: none.

Study notes: tiny ABI-support file.
