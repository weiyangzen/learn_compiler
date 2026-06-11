# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_processpptables.c

Source group: `group-001590-f28fed2328b6`
Grouped report: `Docs/researches/groups/group-001590-f28fed2328b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_processpptables.c`
Purpose: parses/caches the Vega12 VBIOS PowerPlay table, sets platform capabilities, copies limits into generic powerplay structures, and builds the SMU PPTable blob used by runtime code.

Important symbols/configuration:
- Table discovery/cache: `get_powerplay_table()`.
- Validation: `check_powerplay_tables()`.
- Capability mapping: `set_platform_caps()`.
- VBIOS->SMU PPTable augmentation: `append_vbios_pptable()`.
- Main parser: `init_powerplay_table_information()`.
- Lifecycle entrypoints: `vega12_pp_tables_initialize()`, `vega12_pp_tables_uninitialize()`, and exported `vega12_pptable_funcs`.

Dependencies:
- BIOS helpers: `smu_atom_get_data_table`, `pp_atomfwctrl_get_smc_dpm_information`.
- Generic powerplay alloc/copy helpers: `phm_copy_*`, `phm_cap_set/unset`.
- Consumes `ATOM_Vega12_POWERPLAYTABLE` and fills `struct phm_ppt_v3_information`.

Integration role:
- This is the front-end before `vega12_hwmgr.c` runtime initialization; it prepares `hwmgr->pptable` and allocates the `smc_pptable` buffer later uploaded by `vega12_init_smc_table()`.

Risks:
- `append_vbios_pptable()` is a long field-by-field copy, so firmware-struct drift is easy to miss.
- Duplicate assignment to `ppsmc_pptable->Vr2_I2C_address`.
- `hwmgr->soft_pp_table` caches a raw table pointer with size; lifetime assumptions depend on firmware data stability.
- Uninitialize path assumes `hwmgr->pptable` is valid and partially initialized.

Study notes:
- The parser mixes two data channels: static ATOM PowerPlay table contents plus dynamic SMC DPM parameters from atomfwctrl.
- Overdrive limits, power limits, and software shutdown temp are surfaced here for later thermal and UI logic.
