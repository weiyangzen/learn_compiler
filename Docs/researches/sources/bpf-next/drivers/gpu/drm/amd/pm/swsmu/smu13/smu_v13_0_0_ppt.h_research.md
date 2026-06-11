# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.h

Source group: `group-001604-3aeb2606d9af`
Grouped report: `Docs/researches/groups/group-001604-3aeb2606d9af_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.h`
- Purpose: minimal declaration header for the SMU13.0.0 PPT backend.
- Important symbols: `smu_v13_0_0_set_ppt_funcs(struct smu_context *smu)`.
- Dependencies: requires `struct smu_context` from surrounding SMU headers.
- Integration role: used by probing/dispatch code to install the correct backend implementation.
- Risks/study notes: no data definitions here; all behavior lives in the paired `.c` file.
