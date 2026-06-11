# Research: sources/bpf-next/arch/nios2/include/asm/tlb.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/tlb.h`
Purpose: TLB/MMU interface header. Declares `set_mmu_pid()` and intentionally routes generic TLB gathering through `asm-generic/tlb.h`, with a note that range flushing is not optimized enough to use specially. Integration role: MMU backend glue.
