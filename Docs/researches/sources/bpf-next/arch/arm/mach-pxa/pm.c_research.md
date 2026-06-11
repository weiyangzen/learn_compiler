# Research: sources/bpf-next/arch/arm/mach-pxa/pm.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/pm.c`
Purpose: generic platform suspend front-end for PXA CPUs. Key symbols/config: global function table pointer `pxa_cpu_pm_fns`, `pxa_pm_enter()` checksum/save/restore flow, `pxa_pm_prepare()/finish()`, and `pxa_pm_ops` registered at `device_initcall`. Dependencies/integration: SoC files install `pxa_cpu_pm_fns`; architecture suspend path calls into this file through `suspend_set_ops()`. Risks/study notes: resume checksum failure hard-loops by re-entering low power forever; standby skips save/restore entirely by design.
