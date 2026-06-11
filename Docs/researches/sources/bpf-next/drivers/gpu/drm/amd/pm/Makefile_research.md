# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/Makefile

Source group: `group-001580-b34f504aa73c`
Grouped report: `Docs/researches/groups/group-001580-b34f504aa73c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/Makefile`
- Purpose: build wiring for the AMDGPU power-management subtree.
- Important symbols/configuration:
  - `subdir-ccflags-y` injects include paths for register headers, common PM headers, SW SMU generations (`smu11` through `smu15`), powerplay, and legacy DPM.
  - `PM_LIBS = swsmu powerplay legacy-dpm` drives recursive inclusion of subordinate `Makefile`s via `AMD_PM`.
  - `PM_MGR = amdgpu_dpm.o amdgpu_pm.o amdgpu_dpm_internal.o` are the top-level manager objects.
  - Final aggregation is through `AMD_POWERPLAY_FILES += $(AMD_PM_POWER)`.
- Dependencies:
  - Requires `FULL_AMD_PATH` from the surrounding build system.
  - Depends on included per-subdir `Makefile`s to populate additional object lists.
- Integration role: this is the composition point that unifies legacy DPM, PowerPlay, and software SMU code into the DRM AMD build.
- Risks:
  - Build correctness depends heavily on path conventions; a wrong `FULL_AMD_PATH` breaks both includes and recursive `Makefile` inclusion.
  - The object list is appended into `AMD_POWERPLAY_FILES`, so ordering/duplication behavior is controlled externally.
- Study notes:
  - This file shows the PM stack is intentionally layered: common manager wrappers in this directory, implementation families below it.
