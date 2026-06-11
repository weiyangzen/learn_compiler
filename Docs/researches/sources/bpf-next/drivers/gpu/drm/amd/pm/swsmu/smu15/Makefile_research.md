# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/Makefile

Source group: `group-001607-e8b102b5facb`
Grouped report: `Docs/researches/groups/group-001607-e8b102b5facb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/Makefile`
- Purpose: registers the SMU15 source set with the AMD powerplay build.
- Important symbols/config:
  - `SMU15_MGR = smu_v15_0.o smu_v15_0_0_ppt.o smu_v15_0_8_ppt.o`
  - `AMD_SWSMU_SMU15MGR = $(addprefix $(AMD_SWSMU_PATH)/smu15/,$(SMU15_MGR))`
  - Appends to `AMD_POWERPLAY_FILES`.
- Dependencies:
  - Relies on outer make variables `AMD_SWSMU_PATH` and `AMD_POWERPLAY_FILES`.
- Integration role:
  - Determines that the shared SMU15 layer plus two chip-specific backends are compiled into the DRM/AMDGPU powerplay component.
- Risks:
  - Build membership is manual; adding another SMU15 backend requires editing this list.
- Study notes:
  - Good top-level index for which source files make up the SMU15 stack in this subset.
