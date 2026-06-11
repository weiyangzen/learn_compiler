# Research: sources/bpf-next/arch/arm/mach-davinci/da8xx.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/da8xx.h`
- Purpose and role: DA8xx/DA850 register map and exported helpers.
- Key symbols/config: physical/virtual base definitions for SYSCFG, PSC, timers, GPIO, EMIF, RAM, and helper prototypes like `da8xx_get_mem_ctlr()`.
- Dependencies, risks, study notes: widely included. Several macros depend on runtime-mapped globals `da8xx_syscfg0_base`/`da8xx_syscfg1_base`.
