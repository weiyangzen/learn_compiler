# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_0_ppt.h

Source group: `group-001607-e8b102b5facb`
Grouped report: `Docs/researches/groups/group-001607-e8b102b5facb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_0_ppt.h`
- Purpose: declaration header for the SMU15.0.0 backend entry point.
- Important symbols/config:
  - `smu_v15_0_0_set_ppt_funcs(struct smu_context *smu)`.
  - Include guard `__SMU_V15_0_0_PPT_H__`.
- Dependencies:
  - Same pattern as the SMU14 header: requires caller-visible `struct smu_context`.
- Integration role:
  - Public hook used to bind this backend during device/IP selection.
- Risks:
  - None beyond the intentionally minimal surface.
- Study notes:
  - Header is intentionally thin; all behavior lives in the `.c`.
