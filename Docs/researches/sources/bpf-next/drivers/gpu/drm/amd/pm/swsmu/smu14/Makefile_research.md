# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/Makefile

Source group: `group-001606-751660e28589`
Grouped report: `Docs/researches/groups/group-001606-751660e28589_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/Makefile`
- Purpose: build manifest for the SMU14 subdirectory.
- Important configuration:
  - `SMU14_MGR = smu_v14_0.o smu_v14_0_0_ppt.o smu_v14_0_2_ppt.o`
  - `AMD_SWSMU_SMU14MGR` prefixes those with `$(AMD_SWSMU_PATH)/smu14/`.
  - `AMD_POWERPLAY_FILES += $(AMD_SWSMU_SMU14MGR)` injects the SMU14 objects into the larger AMD powerplay build.
- Dependencies/integration: this is the linkage point that ensures the generic SMU14 core and at least two ASIC-specific ppt backends are compiled into the driver.
- Risks: object list ordering and omissions matter; missing a backend here silently removes support at build time.
- Study note: the file confirms `smu_v14_0.c` is shared core code, while `smu_v14_0_0_ppt.c` and `smu_v14_0_2_ppt.c` are per-ASIC policy layers.
