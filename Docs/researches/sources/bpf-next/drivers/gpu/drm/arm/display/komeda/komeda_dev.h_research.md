# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_dev.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_dev.h`
- Purpose: central device-level types, event bit definitions, chip callback table, and public Komeda device API.
- Important symbols/configuration: `KOMEDA_EVENT_*`, `KOMEDA_ERR_*`, event masks, `struct komeda_chip_info`, `struct komeda_events`, `struct komeda_dev_funcs`, display-mode enum, `struct komeda_dev`.
- Dependencies/integration: shared by nearly all Komeda source files; `komeda_dev_funcs` is the core abstraction boundary between generic KMS logic and chip-specific backends like D71.
- Risks/study notes: event categorization also drives logging verbosity and error reporting policy. The `dpmode` model is small but important because it controls pipeline ownership and opmode transitions.
