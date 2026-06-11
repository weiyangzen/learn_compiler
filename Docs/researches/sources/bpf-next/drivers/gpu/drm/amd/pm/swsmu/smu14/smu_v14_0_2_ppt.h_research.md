# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_2_ppt.h

Source group: `group-001607-e8b102b5facb`
Grouped report: `Docs/researches/groups/group-001607-e8b102b5facb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_2_ppt.h`
- Purpose: minimal public declaration for the SMU14.0.2 PPT backend.
- Important symbols/config:
  - `smu_v14_0_2_set_ppt_funcs(struct smu_context *smu)`.
  - Traditional include guard `__SMU_V14_0_2_PPT_H__`.
- Dependencies:
  - Assumes `struct smu_context` is visible from included SMU headers at call sites.
- Integration role:
  - Lets probe/setup code bind the SMU14.0.2 implementation without exposing internal helpers.
- Risks:
  - No local type includes; callers must already include the right SMU headers.
- Study notes:
  - This file exists purely to advertise the backend entry point.
