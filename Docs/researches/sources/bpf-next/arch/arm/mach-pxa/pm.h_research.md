# Research: sources/bpf-next/arch/arm/mach-pxa/pm.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/pm.h`
Purpose: interface contract for SoC-specific suspend backends. Key symbols/config: `struct pxa_cpu_pm_fns`, low-level resume stubs like `pxa25x_finish_suspend`, `pxa27x_finish_suspend`, `pxa3xx_finish_suspend`, and generic PM entry helpers. Dependencies/integration: included by SoC suspend code and the generic PM layer. Risks/study notes: save/restore buffer sizing is driven entirely by `save_count`, so mismatches across implementations would be fatal.
