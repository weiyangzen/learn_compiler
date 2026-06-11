# Research: sources/bpf-next/arch/s390/include/asm/gmap_helpers.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/gmap_helpers.h`
Pure declaration header for KVM guest mapping helpers: zap/discard page ranges, disable COW sharing, and mark PTEs unused. Its role is to expose mm/KVM coupling points around `struct mm_struct` and gmap-backed address spaces. Study notes: behavior is entirely elsewhere; only safe inference here is that guest mappings can force mm policy changes like COW-sharing disablement.
