# Research: sources/bpf-next/drivers/pmdomain/arm/Makefile

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/arm/Makefile`
Purpose: Kbuild mapping for SCMI/SCPI PM-domain drivers. Important symbols/configuration: builds `scmi_perf_domain.o`, `scmi_pm_domain.o`, and `scpi_pm_domain.o` under their config symbols. Dependencies: corresponding Kconfig entries. Integration role: straightforward compilation of the three ARM firmware-backed providers. Risks: none. Study notes: no shared helper source; protocol abstraction comes from firmware libraries instead.
