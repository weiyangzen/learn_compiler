# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_hwmgr.c

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_hwmgr.c`
Purpose: main Vega20 PowerPlay hardware-manager implementation. It initializes backend state, negotiates SMU features/tables, builds DPM clock tables, exposes sysfs/sensor/profile/OD hooks, and wires the ASIC into `pp_hwmgr_func`.

Important symbols/configuration:
- `vega20_hwmgr_funcs` is the integration hub: it binds init/fini, DPM, thermal, fan, BACO, power profile, OD, sensor, and metrics callbacks.
- `vega20_set_default_registry_data()` seeds policy defaults and disables selected SMU features via `registry_data.disallowed_features`; it also conditionally masks ECC and PCIe DPM based on SMU version and feature mask.
- `vega20_init_dpm_defaults()` maps logical `GNLD_*` slots to firmware feature bits and computes per-feature bitmaps/allowed flags.
- `vega20_enable_dpm_tasks()` is the bring-up sequence: set allowed feature mask, upload PPTable, run BTC/AFLL, enable SMU features, override PCIe params, build DPM tables, initialize sustainable clocks, power limit, OD8 defaults.
- `vega20_setup_default_dpm_tables()` populates per-clock `vega20_single_dpm_table` objects from SMU DPM queries or VBIOS boot values, then snapshots `golden_dpm_table`.
- OD8 path is centered in `vega20_od8_*`, especially capability derivation from PPTable/VBIOS limits and live `TABLE_OVERDRIVE` import/export.
- Metrics/sensors use cached `TABLE_SMU_METRICS` reads in `vega20_get_metrics_table()` and expose temperatures, clocks, loads, power, enabled-feature masks, and GPU metrics v1.0.

Dependencies:
- Heavy SMU RPC use through `smum_send_msg_to_smc*`, `smum_smc_table_manager`, `vega20_enable_smc_features`, `vega20_get_enabled_smc_features`.
- Consumes VBIOS/PPT data via `phm_ppt_v3_information`, `pp_atomfwctrl_get_vbios_bootup_values()`, and `PPTable_t`.
- Uses THM/SMUIO/NBIO/PCIe register macros from included ASIC headers for fan/voltage/PCIe state.
- Relies on broader PowerPlay abstractions: `pp_hwmgr`, `platformCaps`, display config, workload/profile enums, sysfs helpers.

Integration role:
- This is the policy layer between generic PowerPlay and Vega20 SMU11 firmware.
- It translates generic DPM/profile/fan/sysfs requests into Vega20-specific SMU commands and register programming.
- It preserves multiple state copies: registry defaults, boot clocks, current DPM tables, golden tables, OD8 settings, feature enablement cache.

Risks:
- Many paths trust firmware table shapes and level counts; `mem_table.count - 2` in OD8 UCLK capability setup is fragile if only one memory DPM level exists.
- Some functions are placeholders/no-ops (`vega20_set_private_data_based_on_pptable`, `vega20_get_performance_level`, voltage-based clock query), so behavior depends on other layers tolerating stubs.
- Unit conversions are mixed (`/100`, `*100`, `*1000`, `<< 8`); mistakes here would misreport or misprogram frequencies/power.
- PCIe override logic mutates both firmware and cached PPTable state; incorrect platform masks could permanently clamp link policy for the session.
- Metrics cache is only 1 ms; fast polling can still hit firmware often.

Study notes:
- Read in order: backend init -> `vega20_enable_dpm_tasks()` -> DPM table builders -> force/adjust rules -> OD8 paths -> sensor/metrics/sysfs emitters.
- Track the distinction between `allowed`, `supported`, and `enabled` in `smu_features[]`; many decisions depend on the exact flag.
- DPM soft/hard min/max semantics differ by clock: DCEF uses hard min upload, most others use soft min/max.
