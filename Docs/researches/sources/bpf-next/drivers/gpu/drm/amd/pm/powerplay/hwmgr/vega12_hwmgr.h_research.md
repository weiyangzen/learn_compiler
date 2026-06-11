# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_hwmgr.h

Source group: `group-001590-f28fed2328b6`
Grouped report: `Docs/researches/groups/group-001590-f28fed2328b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_hwmgr.h`
Purpose: central Vega12 private data/model header. It defines feature indices, DPM table/state types, registry knobs, SMC table cache containers, and the backend struct used by `vega12_hwmgr.c`.

Important symbols/configuration:
- Feature enum `GNLD_*` ending at `GNLD_FEATURES_MAX`; this index space is used everywhere for `smu_features[]`.
- Core state types: `vega12_dpm_level`, `vega12_dpm_state`, `vega12_single_dpm_table`, `vega12_dpm_table`.
- Cached firmware-facing tables: `struct vega12_smc_state_table` containing `PPTable_t`, `Watermarks_t`, `SmuMetrics_t`, `OverDriveTable_t`, etc.
- Policy knobs: `struct vega12_registry_data`.
- Main backend: `struct vega12_hwmgr`.
- Constants controlling pseudo/default policy such as `VEGA12_UMD_PSTATE_*`, `MAX_REGULAR_DPM_NUMBER`, default alpha values, voltage-control modes.

Dependencies:
- Pulls in `vega12/smu9_driver_if.h` for firmware ABI structs and `ppatomfwctrl.h` for voltage tables.
- Assumes external core types from `hwmgr.h`.

Integration role:
- Acts as the shared contract between the runtime manager, thermal code, and PPTable parser.
- Encodes the firmware ABI-adjacent in-memory layout the driver uses before SMU upload/export.

Risks:
- Registry struct contains many flags that are never obviously initialized in the visible code path; behavior can silently depend on zeroed allocation plus selective assignment.
- Duplicate macro definitions for `PPVEGA12_VEGA12DISPLAYVOLTAGEMODE_DFLT` and `PPREGKEY_VEGA12QUADRATICEQUATION_DFLT`.
- `SMC_DPM_FEATURES` and some fields appear unused in the visible subset, which can hide dead or incomplete paths.

Study notes:
- Keep the `GNLD_*` enum aligned mentally with `ppfeature_name[]` and `FEATURE_*_BIT` assignments in `vega12_init_dpm_defaults()`.
- `vega12_hwmgr` is the authoritative map of cached state: DPM tables, watermarks, sensor cache, boot clocks, and fan/overdrive data all live here.
