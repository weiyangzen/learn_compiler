# Research: sources/bpf-next/include/linux/platform_data/itco_wdt.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/itco_wdt.h`
Purpose: Intel TCO watchdog platform resources/config. Key symbols: resource indices `ICH_RES_*` and `struct itco_wdt_platform_data { name[32], version, no_reboot_use_pmc }`. Integration role is giving the watchdog driver chipset-specific versioning and PMC-based `NO_REBOOT` handling. Risks/study: wrong `version` or `no_reboot_use_pmc` changes reboot semantics.
