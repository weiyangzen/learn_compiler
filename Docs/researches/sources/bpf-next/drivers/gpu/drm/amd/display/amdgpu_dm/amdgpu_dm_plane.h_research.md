# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.h

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.h`
- Purpose: External declarations for plane helpers used across DM.
- Important symbols/config: Exposes cursor positioning/update, scaling fill/check helpers, plane buffer attribute fill, plane init, format lookup, blending extraction, and video-format predicate.
- Dependencies/integration: Pulls in `dc.h`, so it is the DM-to-DC surface for plane-related state conversion.
- Risks/study notes: API exposes low-level DC structs directly, which keeps call sites efficient but couples consumers tightly to DC internals and to the lifetime rules of `dc_plane_state` members.
