# Research: sources/bpf-next/arch/hexagon/include/asm/mem-layout.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/mem-layout.h`
Describes Hexagon virtual memory layout: `PAGE_OFFSET`, optional runtime `PHYS_OFFSET`, task/stack size, fixmap and PKMAP layout, and vmalloc bounds. Important symbols are `VMALLOC_START/END`, `FIXADDR_TOP/START`, `PKMAP_BASE`, and `MIN_KERNEL_SEG`. This is central to any MM code using virtual layout; risk is that many values are interdependent and some are derived from runtime `high_memory`.
