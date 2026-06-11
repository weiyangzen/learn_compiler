# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/processpptables.h

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/processpptables.h`
- Purpose: interface for the legacy/general PP-table parser.
- Important symbols: `pptable_funcs`, `pp_tables_hw_clock_info_callback`, `pp_tables_get_num_of_entries()`, `pp_tables_get_entry()`, `pp_tables_get_response_times()`.
- Dependencies: forward declarations only; keeps compile coupling low.
- Integration role: backends like `smu10_hwmgr.c` call through this API to obtain abstract `pp_power_state` objects from VBIOS tables.
- Study notes: callback-based design makes the parser generic across ASIC families with different hardware-state payloads.
