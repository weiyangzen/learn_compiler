# Research: sources/bpf-next/arch/arm/mach-davinci/Makefile

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/Makefile`
- Purpose and role: build graph for common DaVinci, DA850, mux, PM, and SRAM support.
- Key symbols/config: always builds `common.o sram.o devices-da8xx.o da8xx-dt.o`; optional `mux.o`, `da850.o`, `pdata-quirks.o`, `pm_domain.o`, and suspend objects `pm.o sleep.o`.
- Dependencies, risks, study notes: suspend assembly only appears when both clocks exist and `CONFIG_SUSPEND=y`.
