# Research: sources/bpf-next/arch/parisc/include/asm/ldcw.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/ldcw.h`
Wraps the PA `ldcw` primitive, enforces 16-byte lock alignment via `__ldcw_align()`, and exports `__lock_aligned` for SMP lock placement. This is foundational for spinlocks and semaphores; the alignment rule is the critical correctness hazard.
