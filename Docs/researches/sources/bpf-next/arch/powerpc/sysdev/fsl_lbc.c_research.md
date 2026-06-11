# Research: sources/bpf-next/arch/powerpc/sysdev/fsl_lbc.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/fsl_lbc.c`
Provides Freescale Local Bus Controller core services: bank lookup, UPM discovery/pattern execution, controller probe/init, interrupt handling, and suspend register save/restore. Important symbols are `fsl_lbc_addr()`, `fsl_lbc_find()`, `fsl_upm_find()`, `fsl_upm_run_pattern()`, and `fsl_lbc_ctrl_probe()`; risks are the global singleton controller and mostly log-and-wake IRQ recovery behavior.
