# Research: sources/bpf-next/arch/parisc/include/asm/fixmap.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/fixmap.h`
Defines fixed-mapping layout below `__PAGE_OFFSET`, including tmpalias space for alias-safe page copying and fixmap slots for text poking and kexec. It is tightly coupled to page-table layout and assembly address-loading constraints; the hard `<4GB` and 4MB alias-bound assumptions are the notable risks.
