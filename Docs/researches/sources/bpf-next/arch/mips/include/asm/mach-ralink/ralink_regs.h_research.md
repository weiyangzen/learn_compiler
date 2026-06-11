# Research: sources/bpf-next/arch/mips/include/asm/mach-ralink/ralink_regs.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/ralink_regs.h`
Purpose: common Ralink SoC-type enum and system/memory-controller raw accessors. It exports `ralink_soc`, global membase pointers, and `rt_sysc_*`/`rt_memc_*` helpers, integrating SoC detection and MMIO access across RT/MT families. Risks/study: `rt_sysc_m32()` performs read-modify-write without locking, so concurrency expectations belong to callers.
