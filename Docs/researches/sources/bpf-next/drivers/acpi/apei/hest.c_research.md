# Research: sources/bpf-next/drivers/acpi/apei/hest.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/apei/hest.c`
- Purpose: parses the ACPI HEST table and instantiates GHES platform devices while also handling early CMC firmware-first enablement decisions.
- Important symbols/configuration: `hest_disable`, `hest_tab`, `mces` cache for MCA-related entries, `hest_esrc_len()`, `is_ghes_assist_struct()`, generic parser `apei_hest_parse()`, `hest_parse_ghes_count()`, `hest_parse_ghes()`, `hest_ghes_dev_register()`.
- Dependencies: ACPI HEST structures, GHES pool initialization, platform device creation, architecture hook `arch_apei_enable_cmcff()`.
- Integration role: this is the bridge from firmware table contents to runtime GHES devices. It skips GHES_ASSIST structures tied to MCA sources and prevents duplicate source IDs.
- Risks: parsing is strict and disables HEST on overflow/unknown structural problems. GHES device registration happens before pool initialization completes, so cleanup on errors must unregister already-created devices.
- Study notes: the MCA entry cache is only used to recognize later GHES_ASSIST nodes; no GHES_ASSIST implementation exists here beyond skipping them.
