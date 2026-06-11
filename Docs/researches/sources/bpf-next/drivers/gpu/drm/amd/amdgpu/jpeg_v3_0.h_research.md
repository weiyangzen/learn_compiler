# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.h

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.h`
- Purpose: export-only header for the v3.0 IP block descriptor.
- Important symbols: `jpeg_v3_0_ip_block`.
- Integration role: allows amdgpu’s IP discovery tables to reference this version.
- Study notes: no ring or register constants live here; reuse comes from older shared headers.
