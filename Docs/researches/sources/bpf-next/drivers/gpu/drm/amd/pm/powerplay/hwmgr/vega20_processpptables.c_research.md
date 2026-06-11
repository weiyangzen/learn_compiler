# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_processpptables.c

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_processpptables.c`
Purpose: parses Vega20 AtomBIOS PowerPlay tables into generic `phm_ppt_v3_information`, augments the embedded SMU PPTable with extra VBIOS DPM data, and sets platform capabilities.

Important symbols/configuration:
- `get_powerplay_table()` caches the AtomBIOS `powerplayinfo` table in `hwmgr->soft_pp_table`.
- `check_powerplay_tables()` validates format revision, structure size, and embedded `smcPPTable.Version == PPTABLE_V20_SMU_VERSION`.
- `set_platform_caps()` maps VBIOS platform bits to `PHM_PlatformCaps_*`.
- `copy_overdrive_feature_capabilities_array()` allocates/copies OD feature bytes and enables `PHM_PlatformCaps_ACOverdriveSupport` if any feature bit is set.
- `append_vbios_pptable()` copies additional `smc_dpm_info` fields into the cloned `PPTable_t`, including VR mappings, telemetry, GPIO polarity, spread spectrum, and I2C controller definitions.
- `override_powerplay_table_fantargettemperature()` force-sets `FanTargetTemperature` to `105`.
- `vega20_pp_tables_initialize()` allocates `phm_ppt_v3_information`, parses the table, sets caps, and builds the cloned `smc_pptable`; `vega20_pp_tables_uninitialize()` frees all allocated arrays.

Dependencies:
- AtomBIOS access via `smu_atom_get_data_table`, `GetIndexIntoMasterDataTable`.
- Generic helpers `phm_copy_overdrive_settings_limits_array`, `phm_copy_clock_limits_array`, capability setters.
- ABI structs from `smu11_driver_if.h` and `vega20_pptable.h`.

Integration role:
- Supplies `hwmgr->pptable` and `vega20_pptable_funcs`, which `vega20_hwmgr_init()` installs.
- The cloned `smc_pptable` later gets uploaded to SMU in `vega20_init_smc_table()`.

Risks:
- Allocates several variable-length arrays; failures after partial allocation rely on later uninit for cleanup.
- Hard override of `FanTargetTemperature` is policy baked into driver code, not VBIOS.
- `append_vbios_pptable()` assumes `smc_dpm_info_v4_4` layout matches firmware expectations.

Study notes:
- Follow the data path: AtomBIOS table -> `phm_ppt_v3_information` arrays + cloned `PPTable_t` -> `vega20_init_smc_table()` upload.
- This file is where VBIOS capabilities become generic PowerPlay caps.
