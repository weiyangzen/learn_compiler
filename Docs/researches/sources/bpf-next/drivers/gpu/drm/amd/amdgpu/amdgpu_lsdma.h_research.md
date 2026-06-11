# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_lsdma.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_lsdma.h`
Defines the LSDMA function table and exported helpers. The interface is minimal: copy, fill, and an optional memory power-gating update hook.

This header is an ASIC-backend contract, not a full subsystem. Study note: only the common helpers are implemented here; queueing, synchronization, and engine programming details live in backend-specific code outside this subset.
