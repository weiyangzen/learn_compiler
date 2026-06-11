# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/process_pptables_v1_0.h

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/process_pptables_v1_0.h`
- Purpose: exported API for the v1.0 PowerPlay-table parser.
- Important symbols: `pptable_v1_0_funcs`, `get_number_of_powerplay_table_entries_v1_0()`, `get_powerplay_table_entry_v1_0()`.
- Dependencies: `hwmgr.h` for `struct pp_hwmgr`, `pp_power_state`, and `pp_table_func`.
- Integration role: backend hwmgr implementations can bind this parser through `hwmgr->pptable_func`.
- Risks/study notes: callback signature in `get_powerplay_table_entry_v1_0()` shows the parser delegates hardware-state interpretation to ASIC-specific code rather than owning that logic.
