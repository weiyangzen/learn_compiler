# Research: sources/bpf-next/arch/powerpc/include/asm/dt_cpu_ftrs.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/dt_cpu_ftrs.h`
Purpose: interface for device-tree-based CPU feature discovery via `/cpus/features`, which can supersede PVR-based discovery. It cleanly compiles to stubs when disabled.
Key symbols/config: `dt_cpu_ftrs_init()`, `dt_cpu_ftrs_scan()`, `dt_cpu_ftrs_in_use()`, `CONFIG_PPC_DT_CPU_FTRS`.
Integration/risk/study: Important when studying systems where firmware advertises a constrained feature set distinct from raw CPU model assumptions.
