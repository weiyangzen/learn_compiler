# Research: sources/bpf-next/arch/arm/mach-davinci/pdata-quirks.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/pdata-quirks.c`
- Purpose and role: applies legacy `platform_data` registrations for VPIF capture/display on selected DA850 DT boards.
- Key symbols/config: `pdata_init` table, TVP5146 and ADV7343 platform data, VPIF capture/display configs, `pdata_quirks_init()`.
- Dependencies, risks, study notes: this bridges old media drivers that still need board data despite DT boot. Behavior is board-compatible-string-driven and easy to miss when debugging media probe differences between `ti,da850-lcdk` and `ti,da850-evm`.
