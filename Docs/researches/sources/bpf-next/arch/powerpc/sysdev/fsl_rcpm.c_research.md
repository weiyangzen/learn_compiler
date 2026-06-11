# Research: sources/bpf-next/arch/powerpc/sysdev/fsl_rcpm.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/fsl_rcpm.c`
Provides QorIQ RCPM power-management operations for v1/v2 blocks: IRQ masking, CPU state entry/exit, CPU hot-unplug behavior, platform sleep/LPM20 entry, IP power gating, and time-base freeze. `fsl_rcpm_init()` selects `qoriq_pm_ops` from OF match data, so the main study focus is the split between v1 and v2 register semantics and CPU/thread mapping logic.
