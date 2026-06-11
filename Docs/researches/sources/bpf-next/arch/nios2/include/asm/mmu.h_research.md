# Research: sources/bpf-next/arch/nios2/include/asm/mmu.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/mmu.h`
Purpose: declares `mm_context_t` as `unsigned long`. It is a minimal type glue layer for MMU context management used by `mmu_context.h` and MM code. Study note: semantics live elsewhere; this file only fixes storage width.
