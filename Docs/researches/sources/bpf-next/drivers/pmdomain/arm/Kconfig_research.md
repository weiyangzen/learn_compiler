# Research: sources/bpf-next/drivers/pmdomain/arm/Kconfig

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/arm/Kconfig`
Purpose: Kconfig entries for ARM firmware-backed PM-domain drivers. Important symbols/configuration: `ARM_SCMI_PERF_DOMAIN`, `ARM_SCMI_POWER_DOMAIN`, and `ARM_SCPI_POWER_DOMAIN`, all selecting `PM_GENERIC_DOMAINS` when `PM` is enabled. Dependencies: SCMI/SCPI protocol support or `COMPILE_TEST && OF`. Integration role: exposes three related but distinct firmware-backed domain providers: SCMI performance, SCMI power, and legacy SCPI power. Risks: note from help text that SCMI power-domain support may be needed early in boot, so module builds can be awkward operationally. Study notes: the distinction between performance domains and power domains matters because only the former attach OPP tables.
