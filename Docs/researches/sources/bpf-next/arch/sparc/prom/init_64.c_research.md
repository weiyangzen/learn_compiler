# Research: sources/bpf-next/arch/sparc/prom/init_64.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/init_64.c`
Purpose: initialize sparc64 PROM/CIF state and collect basic firmware metadata. Important symbols: `prom_version`, `prom_stdout`, `prom_chosen_node`, `prom_init()`, `prom_init_report()`. Dependencies/integration: calls `prom_cif_init()`, finds `/chosen` and `/openprom`, reads `stdout` and firmware version string, and later reports `prom_root_compatible`. Risks/study notes: unlike sparc32 this is much thinner because CIF/property helpers do most work elsewhere.
