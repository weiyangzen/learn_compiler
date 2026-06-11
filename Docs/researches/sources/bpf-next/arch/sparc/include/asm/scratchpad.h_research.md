# Research: sources/bpf-next/arch/sparc/include/asm/scratchpad.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/scratchpad.h`
Purpose: constant offsets for sun4v scratchpad registers accessed through `ASI_SCRATCHPAD`. Integration is with trap code, CPUID discovery, and TSB state. Study note: comments show ownership split with OBP/hypervisor, which matters when reasoning about writable versus reserved slots.
