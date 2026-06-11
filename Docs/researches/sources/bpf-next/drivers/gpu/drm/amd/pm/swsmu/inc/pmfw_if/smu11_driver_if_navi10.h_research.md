# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_navi10.h

Source group: `group-001598-d582487c5543`
Grouped report: `Docs/researches/groups/group-001598-d582487c5543_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_navi10.h`
- Full SMU11/NV1X firmware interface header covering feature bits, PPTable schema, watermarks, overdrive tables, several metrics layouts, AVFS/debug data, out-of-band monitor data, I2C command tables, workload bits, and firmware table IDs.
- Important symbols include `PPTable_t`, `DriverSmuConfig_t`, `OverDriveTable_t`, `Watermarks_t`, `OutOfBandMonitor_t`, the `SmuMetrics_NV1X_t` union and its legacy/NV12 variants, plus extensive `FEATURE_*`, `WORKLOAD_PPLIB_*`, `TABLE_*`, and `UCLK_SWITCH_*` constants.
- Dependencies connect directly to generic swSMU paths for power profiles, watermarks, PPTable upload, metrics caching, overdrive, I2C, fan control, and table transfer; backend Navi10/NV12 code must select the right metrics/table format variant when serving generic requests.
- Integration role is the binary schema behind much of the visible generic behavior in `amdgpu_smu.c`: clock/range programming, fan policy, BACO/GFXOFF-related features, display watermarks, board telemetry, and GPU metrics all ultimately encode against these layouts and bit definitions.
- Main risks are ABI/version complexity and format branching: there are multiple metrics struct versions, many reserved/padding fields, board-specific electrical parameters, and numerous packed unit/Q-format fields; study should start with `FEATURE_*`, `TABLE_*`, `PPTable_t` sections, then the metrics unions and watermark/overdrive tables.
