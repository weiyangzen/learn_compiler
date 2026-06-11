# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pmu.c

Source group: `group-001327-334fdad0dfeb`
Grouped report: `Docs/researches/groups/group-001327-334fdad0dfeb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pmu.c`
- Purpose: registers AMDGPU perf PMUs and sysfs event descriptors for supported ASIC/IP combinations, then routes perf operations to DF/XGMI counter backends.
- Important symbols: `struct amdgpu_pmu_entry` tracks one PMU device node; static config tables (`vega20_config`, `df_vega20_config`, `arcturus_config`) define formats/events/types; perf callbacks are `amdgpu_perf_event_init/start/read/stop/add/del`.
- Configuration: PMU exposure differs by ASIC and PMU type. `AMDGPU_PMU_PERF_TYPE_ALL` uses the raw config `type` field at bits `56-63`; PMU-specific nodes like DF omit that field. Sysfs entries are auto-built from `amdgpu_pmu_attr` tables.
- Dependencies: Linux perf core, sysfs attribute groups, ASIC-type detection, and `adev->df.funcs->{pmc_start,pmc_stop,pmc_get_count}` for actual hardware access.
- Integration role: connects `perf` userspace to AMDGPU Data Fabric/XGMI counters and exposes discoverable event strings under `/sys/bus/event_source/devices/...`.
- Risks: the implementation only supports a small hardcoded event set. Error handling is mostly allocation/registration based; unsupported `config_base` values silently do little. Counter ownership is delegated to DF callbacks, so wrong `idx` handling there would break accounting.
- Study notes: understand the distinction between PMU-typed and event-config-typed devices; that explains why some sysfs event strings include `type=0x...` and some do not.
