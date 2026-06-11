# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/Makefile

Source group: `group-001581-cfb63d7282f0`
Grouped report: `Docs/researches/groups/group-001581-cfb63d7282f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/Makefile`
This make fragment wires legacy DPM sources into the broader AMD powerplay build.

Important configuration:
- Base path: `AMD_LEGACYDPM_PATH = ../pm/legacy-dpm`.
- Always-built manager object: `legacy_dpm.o`.
- Conditional objects:
  - `kv_dpm.o kv_smc.o` when `CONFIG_DRM_AMDGPU_CIK` is enabled.
  - `si_dpm.o si_smc.o` when `CONFIG_DRM_AMDGPU_SI` is enabled.
- Final integration appends expanded paths into `AMD_POWERPLAY_FILES`.

Integration role:
- It is the build-time switchboard for older Southern Islands / Sea Islands / Kaveri-era PM code.

Risks and study notes:
- Build composition depends entirely on Kconfig symbols; missing config means functionality is not compiled, not merely disabled at runtime.
- The naming shows “legacy-dpm” is still part of the unified `AMD_POWERPLAY_FILES` pipeline rather than a separate subsystem.
