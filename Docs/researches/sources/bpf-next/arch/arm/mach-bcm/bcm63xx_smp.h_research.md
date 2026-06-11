# Research: sources/bpf-next/arch/arm/mach-bcm/bcm63xx_smp.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/bcm63xx_smp.h`
- Purpose and role: tiny header exposing `bcm63xx_pmb_power_on_cpu()`.
- Key symbols/config: forward declaration of `struct device_node` and the PMB helper.
- Dependencies, risks, study notes: only coordination glue between SMP and PMB code.
