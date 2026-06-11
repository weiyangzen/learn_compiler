# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.h

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.h`
- Purpose: minimal interface header for JPEG v2.5/v2.6.
- Important symbols: `enum amdgpu_jpeg_v2_6_sub_block` and exports for `jpeg_v2_5_ip_block` / `jpeg_v2_6_ip_block`.
- Integration role: supports RAS poison-status queries by naming the JPEG sub-blocks.
- Study notes: almost all behavior is in the `.c`; this header mainly exposes versioned block descriptors.
