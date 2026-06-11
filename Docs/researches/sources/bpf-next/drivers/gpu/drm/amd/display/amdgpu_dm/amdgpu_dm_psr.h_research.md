# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_psr.h

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_psr.h`
- Purpose: Public PSR interface for DM.
- Important symbols/config: `AMDGPU_DM_PSR_ENTRY_DELAY` and the small set of capability/setup/enable/disable/status prototypes.
- Dependencies/integration: Included by DM components needing to gate PSR around display updates or modesets.
- Risks/study notes: Header is straightforward; behavior complexity lives in the `.c` file and in DC power/link services.
