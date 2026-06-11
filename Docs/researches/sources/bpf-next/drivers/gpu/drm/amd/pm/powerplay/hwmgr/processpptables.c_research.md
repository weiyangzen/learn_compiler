# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/processpptables.c

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/processpptables.c`
- Purpose: legacy/general PowerPlay-table parser for older `ATOM_PPLIB_POWERPLAYTABLE*` formats, including extended-header tables for multimedia clocks, CAC/TDP, and DPM dependencies.
- Important symbols/config:
  - Numerous offset helpers (`get_vce_*`, `get_uvd_*`, `get_samu_*`, `get_acp_*`, `get_cacp_tdp_table_offset()`, `get_sclk_vdd_gfx_table_offset()`).
  - `soft_dummy_pp_table[]`: baked-in fallback PP table for `CHIP_RAVEN`.
  - Lifecycle via `pptable_funcs` with `pp_tables_initialize()` / `pp_tables_uninitialize()`.
  - State readers: `pp_tables_get_num_of_entries()`, `pp_tables_get_entry()`, VCE state helpers.
  - Table translators for generic clock/voltage dependency tables, UVD/VCE/SAMU/ACP tables, CAC leakage, phase shedding, PPM, overdrive limits.
- Dependencies: AtomBIOS structures from `pptable.h`/`atombios.h`, Linux allocation helpers, DRM/AMDGPU types, `hwmgr.h`, `hardwaremanager.h`.
- Integration role: central bridge from old VBIOS PP tables to `hwmgr->dyn_state`, thermal config, overdrive limits, and state enumeration used by many older ASIC backends; `smu10_hwmgr.c` still binds to this parser.
- Risks:
  - Same raw offset arithmetic pattern as the v1.0 parser, with minimal size/bounds checking.
  - Parser behavior depends on `usTableSize` and extended-header version constants; wrong firmware sizes cause skipped features rather than explicit failure.
  - The Raven dummy table is a hardcoded binary blob, so debugging Raven bring-up requires understanding this synthetic path, not just actual VBIOS contents.
- Study notes: this file is the compatibility parser; compare with `process_pptables_v1_0.c` to see AMD’s shift from mixed legacy tables to more explicit per-subtable schemas.
