# Research: sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_pm_ops.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_pm_ops.c`
- Purpose/role: supplies `fsl_pm_ops` hooks for non-CoreNet-RCPM 85xx SMP/PM coordination, mainly timebase freeze plus optional CPU-offline hooks.
- Key symbols/deps: `mpc85xx_pm_ops`, `mpc85xx_setup_pmc()`, `mpc85xx_freeze_time_base()`, `qoriq_pm_ops`, GUTS `devdisr` bits `CCSR_GUTS_DEVDISR_TB0/TB1`.
- Risks/study notes: `irq_mask`, `irq_unmask`, and `cpu_up_prepare` are stubbed under `CONFIG_FSL_PMC`; hotplug paths rely on these hooks existing but they intentionally do little here.
