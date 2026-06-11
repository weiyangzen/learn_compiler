# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/Makefile

Source group: `group-001603-8b522ff4a4dc`
Grouped report: `Docs/researches/groups/group-001603-8b522ff4a4dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/Makefile`
- Purpose: build manifest for SMU13 support objects.
- Important symbols: `SMU13_MGR` lists `smu_v13_0.o` plus multiple ASIC-specific policy files including `aldebaran_ppt.o`, `yellow_carp_ppt.o`, and several `smu_v13_0_x_ppt.o` variants; `AMD_SWSMU_SMU13MGR` and `AMD_POWERPLAY_FILES += ...` attach them to the driver build.
- Dependencies: top-level AMDGPU build variables and `$(AMD_SWSMU_PATH)`.
- Integration role: build-time inventory showing SMU13’s split between a shared core and many ASIC-specific frontends.
- Risks: this file is the source of truth for which SMU13 ASIC implementations are compiled; omissions here become missing runtime support.
- Study notes: useful to place `aldebaran_ppt.c` in context: it is one of several SMU13 policy modules, not the common layer.
