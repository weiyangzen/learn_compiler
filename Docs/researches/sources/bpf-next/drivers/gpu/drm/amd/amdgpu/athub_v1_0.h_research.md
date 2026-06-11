# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v1_0.h

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v1_0.h`
- Minimal interface header for the v1.0 ATHUB backend.
- Exposes only `athub_v1_0_set_clockgating()` and `athub_v1_0_get_clockgating()`.
- Integration role: lets higher-level IP block code dispatch clock-gating operations without seeing implementation details.
