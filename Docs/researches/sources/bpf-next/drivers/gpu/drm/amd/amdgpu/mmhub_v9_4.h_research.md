# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.h

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.h`
Purpose: declaration header for `mmhub_v9_4_funcs` and the exported `mmhub_v9_4_ras` block descriptor. Integration role: unlike the simpler MMHUB headers, this one also exposes RAS integration state. Study note: presence of `amdgpu_mmhub_ras` export signals that v9.4 is not just a VM backend but also a RAS provider.
