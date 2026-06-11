# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_cyan_skillfish.h

Source group: `group-001598-d582487c5543`
Grouped report: `Docs/researches/groups/group-001598-d582487c5543_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_cyan_skillfish.h`
- Small SMU11 interface header for Cyan Skillfish focused on table IDs and metrics schema rather than the full PPTable complexity seen on dGPU families.
- Important symbols are `MP1_DRIVER_IF_VERSION`, `TABLE_*` constants, `SmuMetricsTable_t`, and `SmuMetrics_t`; the metrics schema mixes CPU core/L3 telemetry, GFX/SOC clocks, rail voltage/current/power, socket power, temperatures, and throttle status.
- Dependencies are backend metric readers and the generic metric-export path in `amdgpu_smu.c`, especially `smu_sys_get_gpu_metrics()` and any table-transfer logic keyed by these table IDs.
- Integration role is an ASIC-specific telemetry ABI: it tells the backend how to interpret the firmware metrics blob and which table indices exist for BIOS, tools, and driver consumers.
- Risks are fixed-shape assumptions and units: arrays are hard-coded for six CPU cores and two L3s, temperatures are centi-Celsius, power is mW, and table numbering must be mapped correctly because it does not mirror the generic `SMU_TABLE_*` enum one-for-one.
