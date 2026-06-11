# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pmu.h

Source group: `group-001327-334fdad0dfeb`
Grouped report: `Docs/researches/groups/group-001327-334fdad0dfeb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pmu.h`
- Purpose: defines PMU perf types, raw config type encoding, and init/fini entry points.
- Important symbols: `enum amdgpu_pmu_perf_type`, `enum amdgpu_pmu_event_config_type`, `AMDGPU_PMU_EVENT_CONFIG_TYPE_SHIFT`, `AMDGPU_PMU_EVENT_CONFIG_TYPE_MASK`.
- Dependencies: consumed by `amdgpu_pmu.c` and by any code preparing perf raw configs.
- Integration role: documents that `AMDGPU_PMU_PERF_TYPE_ALL` multiplexes multiple event families through the top byte of `attr.config`.
- Risks/study notes: the raw-config encoding is part of the userspace contract for these PMUs; changing the shift/mask would break perf tooling.
