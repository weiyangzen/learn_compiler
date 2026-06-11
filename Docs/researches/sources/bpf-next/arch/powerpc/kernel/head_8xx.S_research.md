# Research: sources/bpf-next/arch/powerpc/kernel/head_8xx.S

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/head_8xx.S`
Purpose: 8xx-specific low-level boot, MMU setup using large-page TLBs, exception vectors, software tablewalk TLB miss handling, and platform-specific bug workarounds. Important symbols are `initial_mmu`, `start_here`, `InstructionTLBMiss`, `DataStoreTLBMiss`, `DataTLBError`, `FixupPGD`, and `FixupDAR`; it reuses `head_32.h` macros and adds 8xx-only perf/debug counter hooks under `CONFIG_PERF_EVENTS`. Integration is with 8xx MMU SPRs (`MI_*`, `MD_*`, `M_TWB`) and later C `machine_init`/`MMU_init`; risks are high because correctness depends on exact PTE bit rewriting, DCBX/DCBI fault fixups, and special-case handling for CPU15 adjacent-page invalidation.
