# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.h

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.h`
- Purpose: exported declaration header for the reusable GFX9 helper layer.
- Important symbols/configuration: declares queue lock helpers, HQD/HIQ load/destroy/dump helpers, debug-trap APIs, address-watch APIs, wait-count builders, CU occupancy, trap handler setup, and queue reset/query entry points.
- Dependencies/integration: other ASIC-specific source files compose their `kfd2kgd_calls` tables from these declarations instead of reimplementing shared GFX9 logic.
- Risks/study notes: this header defines a large reuse surface, so changes here ripple into multiple ASIC backends; no visible include guard/type includes in the snippet, so it assumes a controlled inclusion context.
