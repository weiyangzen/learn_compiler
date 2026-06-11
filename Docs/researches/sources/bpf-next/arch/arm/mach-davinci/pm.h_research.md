# Research: sources/bpf-next/arch/arm/mach-davinci/pm.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/pm.h`
- Purpose and role: PM assembly/C shared config structure and suspend stub declarations.
- Key symbols/config: `struct davinci_pm_config`, commentary warning that `sleep.S` assumes member order, `davinci_cpu_suspend` and size symbols.
- Dependencies, risks, study notes: field reordering would break suspend instantly; this is the critical ABI header for deep sleep.
