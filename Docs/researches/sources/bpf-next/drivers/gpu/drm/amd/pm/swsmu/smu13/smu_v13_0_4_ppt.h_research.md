# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_4_ppt.h

Source group: `group-001604-3aeb2606d9af`
Grouped report: `Docs/researches/groups/group-001604-3aeb2606d9af_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_4_ppt.h`
- Purpose: declaration header for the SMU13.0.4 PPT backend.
- Important symbols: `smu_v13_0_4_set_ppt_funcs(struct smu_context *smu)`.
- Dependencies: expects the shared SMU type definitions to provide `struct smu_context`.
- Integration role: lets probe/dispatch code select the APU backend at runtime.
- Risks/study notes: header is intentionally thin; all substantive policy is in the paired `.c` implementation.
