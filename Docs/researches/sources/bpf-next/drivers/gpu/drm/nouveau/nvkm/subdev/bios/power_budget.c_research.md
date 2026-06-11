# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/power_budget.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/power_budget.c`
Purpose: parses BIOS power-budget tables and exposes header plus per-entry watt values. Important symbols: `nvbios_power_budget_table()`, `nvbios_power_budget_header()`, `nvbios_power_budget_entry()`; supports versions `0x20` and `0x30`. Dependencies/integration: BIT `'P'`; consumers get `cap_entry`, entry count, and min/avg/max watt fields. Risks/study: header validation checks `cap_entry` bounds but leaves some version-dependent semantics opaque.
