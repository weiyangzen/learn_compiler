# Research: sources/bpf-next/arch/powerpc/include/asm/fsl_pm.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/fsl_pm.h`
- Purpose: platform power-management interface for Freescale/QorIQ-class PowerPC systems.
- Important symbols: state constants `E500_PM_*`, platform sleep constants, flags `FSL_PM_SLEEP` / `FSL_PM_DEEP_SLEEP`, `struct fsl_pm_ops`, global `qoriq_pm_ops`, `fsl_rcpm_init()`.
- Dependencies/integration: consumers call through `qoriq_pm_ops` for CPU state transitions, interrupt masking, timebase freezing, IP power retention, and platform sleep entry.
- Risks/study notes: ops table mixes per-CPU and platform-wide actions; null-pointer handling is up to callers, not the header.
