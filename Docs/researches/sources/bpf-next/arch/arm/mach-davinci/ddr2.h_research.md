# Research: sources/bpf-next/arch/arm/mach-davinci/ddr2.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/ddr2.h`
- Purpose and role: minimal DDR2 controller suspend bits for assembly PM path.
- Key symbols/config: `DDR2_SDRCR_OFFSET`, `DDR2_SRPD_BIT`, `DDR2_MCLKSTOPEN_BIT`, `DDR2_LPMODEN_BIT`.
- Dependencies, risks, study notes: consumed by `sleep.S`; these bits are part of the low-level deep-sleep DDR handoff.
