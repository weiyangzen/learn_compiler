# Research: sources/bpf-next/drivers/pmdomain/actions/Kconfig

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/actions/Kconfig`
Purpose: Kconfig for Actions Semi SPS power-domain support. Important symbols/configuration: hidden helper symbol `OWL_PM_DOMAINS_HELPER` and user-visible `OWL_PM_DOMAINS` bool selecting `PM_GENERIC_DOMAINS`. Dependencies: gated by `ARCH_ACTIONS || COMPILE_TEST` and `PM`. Integration role: separates shared helper compilation from the actual SPS driver, with `OWL_PM_DOMAINS` selecting the helper automatically. Risks: helper symbol is not user-visible, so build assumptions rely on the select chain staying intact. Study notes: this pair maps directly to `owl-sps-helper.o` and `owl-sps.o`.
