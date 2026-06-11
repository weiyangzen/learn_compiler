# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_enums.h

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_enums.h`
Purpose: SI-specific constant/mask definitions used by power-management/RLC code.  
Important symbols/configuration: priority bits (`PRIORITY_*`), GFX status bits, RLC field packers/masks (`RLC_PUD`, `RLC_PDD`, `RLC_TTPD`, `RLC_MSD`), and fixed offsets like `RLC_SAVE_AND_RESTORE_STARTING_OFFSET`.  
Dependencies/integration role: shared metadata header for SI power/RLC programming paths.  
Risks/study notes: these are raw bit encodings without type safety; readers need surrounding code to understand which registers consume them.
