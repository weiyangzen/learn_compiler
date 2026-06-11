# Research: sources/bpf-next/arch/m68k/include/asm/macints.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/macints.h`
Purpose: Mac68k IRQ namespace, including source-base partitioning and named IRQ aliases for VIA, PSC, NuBus, and Baboon. Important symbols are `VIA1_SOURCE_BASE` through `BABOON_SOURCE_BASE`, `NUM_MAC_SOURCES`, `IRQ_SRC/IRQ_IDX`, and the many `IRQ_MAC_*` aliases. Integration role is translating Macintosh interrupt-controller structure into stable Linux IRQ numbers. Risk/study note: the numbering scheme is compact and encoded by shifts/masks; off-by-8 mistakes are easy when adding new sources.
