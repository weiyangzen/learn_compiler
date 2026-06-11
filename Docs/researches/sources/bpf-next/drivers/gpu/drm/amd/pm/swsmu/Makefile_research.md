# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/Makefile

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/Makefile`
- Purpose: top-level build glue for the newer `swsmu` subtree, not legacy `smumgr`; it pulls sub-Makefiles for `smu11` through `smu15` and adds common manager objects.
- Important symbols/config: `AMD_SWSMU_PATH`, `SWSMU_LIBS = smu11 smu12 smu13 smu14 smu15`, included per-generation Makefiles, and `SWSMU_MGR = amdgpu_smu.o smu_cmn.o`.
- Dependencies/integration: depends on outer variables like `FULL_AMD_PATH` and appends into `AMD_POWERPLAY_FILES`; this is build-time integration rather than runtime code.
- Risks/study notes: the generation list is manual, so adding/removing an SMU family requires Makefile edits in two places; useful for understanding where newer SMU support diverges from the older `powerplay/smumgr` path.
