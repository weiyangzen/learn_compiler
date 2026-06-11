# Research: sources/bpf-next/drivers/pmdomain/actions/Makefile

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/actions/Makefile`
Purpose: Kbuild mapping for the Actions pmdomain objects. Important symbols/configuration: `owl-sps-helper.o` under `CONFIG_OWL_PM_DOMAINS_HELPER` and `owl-sps.o` under `CONFIG_OWL_PM_DOMAINS`. Dependencies: Kbuild symbol selection from the matching Kconfig. Integration role: keeps the helper reusable/exported while allowing the main driver to be gated separately. Risks: none beyond config mismatch. Study notes: the helper exports a symbol consumed by the main driver.
