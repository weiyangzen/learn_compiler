# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_1.h

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_1.h`
Purpose: minimal declaration header for the v3.0.1 MMHUB ops table. Important symbol: `extern const struct amdgpu_mmhub_funcs mmhub_v3_0_1_funcs;`. Dependencies: requires the shared `amdgpu_mmhub_funcs` type from broader AMDGPU headers. Integration role: lets ASIC init code bind this implementation without exposing internal helpers. Risk/study note: no local version metadata or feature flags live here; all behavior is in the `.c`.
