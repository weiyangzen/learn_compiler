# Research: sources/bpf-next/arch/sparc/include/asm/switch_to.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/switch_to.h`
Purpose: wrapper selecting 32-bit or 64-bit context-switch implementation. Integration is through scheduler core’s `switch_to()` include point. No local behavior beyond variant dispatch.
