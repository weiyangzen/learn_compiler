# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_processpptables.c

Source group: `group-001589-50cdaaf19ff7`
Grouped report: `Docs/researches/groups/group-001589-50cdaaf19ff7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_processpptables.c`
- Purpose: parses the Vega10 PowerPlay table from VBIOS/firmware into runtime `phm_ppt_v2_information` structures and platform capabilities.
- Important symbols/configuration: `get_powerplay_table()` caches the raw table in `hwmgr->soft_pp_table`; `check_powerplay_tables()` validates minimum structure presence; `set_platform_caps()` maps BIOS capability bits to `PHM_PlatformCaps_*`; `vega10_pptable_funcs` exposes init/fini callbacks.
- Parsing flow: `vega10_pp_tables_initialize()` allocates `hwmgr->pptable`, fetches the BIOS PPTable, validates it, initializes thermal settings, overdrive limits, extended dependency tables, and DPM2 parameters. `vega10_pp_tables_uninitialize()` frees the allocated derived tables.
- Table conversion helpers: `get_*_dependency_table()` routines convert packed atom tables into heap-allocated runtime clock/voltage tables. `get_tdp_table()` handles power-tune revisions 5/6/else(V3), including I2C line translation through `get_scl_sda_value()`. `get_pcie_table()` trims entries to the number of GFXCLK levels. `get_hard_limits()` currently always uses `entries[0]`.
- Dependencies/integration: depends on Atom BIOS table access (`smu_atom_get_data_table`, `GetIndexIntoMasterDataTable`), Linux allocation helpers (`kzalloc_flex`, `kzalloc`, `kfree`), PCI IDs for one DCEFCLK workaround, and runtime PowerPlay state/capability containers in `pp_hwmgr`.
- Risks: parsing is offset-based and trusts many subtable offsets after only minimal top-level validation. `vega10_get_powerplay_table_entry()` checks `entry_index <= ucNumEntries` but then indexes `states[entry_index]`, which looks off-by-one for zero-based arrays. `get_vddc_lookup_table()` allocates `max_levels` entries but sets `count` to firmware `ucNumEntries` without checking it fits. The DCEFCLK “pioneer cards” workaround mutates table shape based on PCI device/revision IDs.
- Study notes: this file is the bridge from packed BIOS data to the higher-level hwmgr runtime model. Most later thermal/powertune code relies on the derived `tdp_table`, dependency tables, and capability bits produced here.
