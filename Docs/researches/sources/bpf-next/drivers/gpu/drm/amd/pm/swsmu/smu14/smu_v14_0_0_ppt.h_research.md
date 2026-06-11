# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_0_ppt.h

Source group: `group-001606-751660e28589`
Grouped report: `Docs/researches/groups/group-001606-751660e28589_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_0_ppt.h`
- Purpose: declaration header for the SMU14.0.0-family ppt backend.
- Important symbol: `smu_v14_0_0_set_ppt_funcs(struct smu_context *smu)`.
- Dependencies/integration: used by higher-level SMU selection code to install this backend’s function table and mappings.
- Risks: minimal; correctness depends on staying aligned with the implementation symbol and header guard.
- Study note: this mirrors the other ppt headers and reinforces the backend-registration pattern used throughout `swsmu`.
