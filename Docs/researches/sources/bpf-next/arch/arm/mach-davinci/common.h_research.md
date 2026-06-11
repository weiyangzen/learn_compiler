# Research: sources/bpf-next/arch/arm/mach-davinci/common.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/common.h`
- Purpose and role: central SoC-description structure and common helper declarations.
- Key symbols/config: `struct davinci_soc_info`, `DAVINCI_INTC_IRQ()`, `davinci_common_init()`, `davinci_pm_init()`, `pdata_quirks_init()`, `SRAM_SIZE`.
- Dependencies, risks, study notes: many subsystems read physical bases from `davinci_soc_info`; mis-population there corrupts later ioremap users.
