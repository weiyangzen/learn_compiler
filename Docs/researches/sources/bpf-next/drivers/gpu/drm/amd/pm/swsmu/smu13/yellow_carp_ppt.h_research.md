# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/yellow_carp_ppt.h

Source group: `group-001606-751660e28589`
Grouped report: `Docs/researches/groups/group-001606-751660e28589_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/yellow_carp_ppt.h`
- Purpose: declaration header for the Yellow Carp backend.
- Important symbol: `yellow_carp_set_ppt_funcs(struct smu_context *smu)`.
- Dependencies/integration: included where the SMU 13 Yellow Carp backend is selected; mirrors the implementation’s function-pointer registration model.
- Risks: only synchronization/visibility issues if the implementation symbol changes.
- Study note: like the 13.0.7 header, this is intentionally minimal and indicates backend discovery is table-driven elsewhere.
