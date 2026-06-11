# Research: sources/bpf-next/arch/arm/mach-davinci/devices-da8xx.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/devices-da8xx.c`
- Purpose and role: holds shared DA8xx device-related globals and lazy DDR2 controller mapping.
- Key symbols/config: global `da8xx_syscfg0_base`, `da8xx_syscfg1_base`, `da8xx_get_mem_ctlr()`, and many base-address constants.
- Dependencies, risks, study notes: visible subset only exposes the DDR2 mapping helper used by PM. The mapping is cached globally and warns on failure.
