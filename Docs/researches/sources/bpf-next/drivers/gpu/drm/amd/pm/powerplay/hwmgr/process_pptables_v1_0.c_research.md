# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/process_pptables_v1_0.c

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/process_pptables_v1_0.c`
- Purpose: parser/initializer for newer PowerPlay table format (`pptable_v1_0`) used by Tonga/Fiji/Polaris-era hwmgr code.
- Important symbols:
  - Lifecycle: `pp_tables_v1_0_initialize()`, `pp_tables_v1_0_uninitialize()`, exported via `pptable_v1_0_funcs`.
  - BIOS access: `get_powerplay_table()` caches `PowerPlayInfo` from AtomBIOS in `hwmgr->soft_pp_table`.
  - Table translators: `get_vddc_lookup_table()`, `get_*_dependency_table()`, `get_pcie_table()`, `get_cac_tdp_table()`, `get_gpio_table()`, `get_hard_limits()`.
  - State/VCE accessors: `get_number_of_powerplay_table_entries_v1_0()`, `get_powerplay_table_entry_v1_0()`, `ppt_get_vce_state_table_entry_v1_0()`.
- Dependencies: `pp_debug.h` assertions, `linux/slab.h` allocators, AtomBIOS helpers, many `phm_*` software table types from `hwmgr.h` and related headers.
- Integration role: converts packed firmware tables into heap-backed `phm_ppt_v1_information` structures and populates `hwmgr->platform_descriptor`, `hwmgr->thermal_controller`, `hwmgr->dyn_state`, and VCE state caches for backend-specific code.
- Risks:
  - Heavy reliance on unchecked offset arithmetic into the BIOS blob; guards mostly validate nonzero entry counts, not full bounds against `soft_pp_table_size`.
  - Revision-based type punning (`ucRevId < 1`, `< 3`, `< 4`, `>= 9`) is central; any undocumented firmware variant can misparse silently.
  - A few conversions look suspicious, e.g. `le16_to_cpu()` applied to 8-bit fan fields and `get_gpio_table()` asserting but not failing hard.
- Study notes: read this together with `pptable_v1_0.h`; the parser is mostly a field-by-field ABI decoder plus capability plumbing.
