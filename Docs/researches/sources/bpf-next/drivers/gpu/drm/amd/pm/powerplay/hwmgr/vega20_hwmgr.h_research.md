# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_hwmgr.h

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_hwmgr.h`
Purpose: private Vega20 PowerPlay state/types header. It defines feature indices, DPM/OD/thermal/runtime structures, registry knobs, and constants consumed by the `.c` files.

Important symbols/configuration:
- `GNLD_*` enum indexes the per-feature `smu_features[]` cache; code assumes exact ordering when translating `disallowed_features`.
- `struct vega20_hwmgr` is the central backend object: DPM tables, boot state, registry data, OD8/ODN data, SMU table mirrors, feature cache, metrics cache, display timing, power-gating booleans.
- `struct vega20_smc_state_table` mirrors firmware tables in RAM: `PPTable_t`, `Watermarks_t`, `SmuMetrics_t`, `OverDriveTable_t`, etc.
- `struct vega20_single_dpm_table` + `struct vega20_dpm_state` model per-domain clock levels and current soft/hard limits.
- OD8 definitions split capabilities (`enum OD8_FEATURE_ID`) from setting slots (`enum OD8_SETTING_ID`).
- Constants like `VG20_CLOCK_MAX_DEFAULT`, `VEGA20_UMD_PSTATE_*`, `WaterMarksExist/Loaded` drive policy defaults and state tracking.

Dependencies:
- Pulls in `hwmgr.h`, `smu11_driver_if.h`, and `ppatomfwctrl.h`; many embedded types come from SMU11 interface headers.
- `PPTable_t`, `Watermarks_t`, `OverDriveTable_t`, `gpu_metrics_v1_0`, `DpmActivityMonitorCoeffInt_t` are external ABI-shaped structs.

Integration role:
- Acts as the contract between Vega20-specific implementation files.
- Encodes the backend memory layout expected by init, thermal, powertune, and PPT processing code.

Risks:
- Feature-bit/index coupling is brittle: the `.c` file derives `allowed` from `disallowed_features >> i`, so enum reordering breaks policy.
- Multiple “default” sentinel values are `0xffffffff`; code must distinguish “unset/default” from meaningful high values.
- Structure fields mirror firmware ABI tables; layout or version mismatches would be severe.

Study notes:
- Start with `vega20_hwmgr`, `smu_features`, `vega20_registry_data`, `vega20_dpm_table`, and OD8 enums; those are referenced throughout the implementation.
- `VG20_PSUEDO_*` constants appear defined but are not visibly used in this subset.
