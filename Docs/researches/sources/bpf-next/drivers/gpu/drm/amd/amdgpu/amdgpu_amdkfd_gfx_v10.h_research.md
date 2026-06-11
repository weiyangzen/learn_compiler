# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.h

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.h`
- Purpose: declaration header for exported GFX10 debug/watch/wait-count/reset helpers.
- Important symbols/configuration: prototypes for debug trap enable/disable/override, wave launch mode, address-watch set/clear, wait-count helpers, and HQD reset/query helpers.
- Dependencies/integration: reused by both `gfx_v10.c` and `gfx_v10_3.c` to share non-ASIC-specific debug functionality.
- Risks/study notes: this header exposes only the shared/debug subset, not the full queue-load path; no visible include guard in the snippet.
