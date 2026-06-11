# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/Makefile

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/Makefile`
Purpose: kernel build recipe for the `amdgpu` DRM driver, assembling the core module plus many ASIC/IP-specific object files and optional feature blocks.

Important configuration:
- `ccflags-y` injects include paths across AMD GPU subtrees: `include`, `pm`, `acp`, display/DC, `amdkfd`, and `ras`.
- `GCOV_PROFILE := y` is enabled when `CONFIG_GCOV_PROFILE_AMDGPU` is set.
- `subdir-ccflags-y += -Wno-override-init` locally suppresses a DRM-subsystem warning; `CONFIG_DRM_AMDGPU_WERROR` upgrades warnings to errors.
- `obj-$(CONFIG_DRM_AMDGPU) += amdgpu.o` is the module entry.
- Feature gates pull in major subsystems:
  - `CONFIG_HSA_AMD`: KFD integration via included `amdkfd/Makefile`
  - `CONFIG_DRM_AMD_ACP`: ACP audio/IP support via included `acp/Makefile`
  - `CONFIG_DRM_AMD_DC`: display core via included display Makefile
  - `CONFIG_DRM_AMD_ISP`: ISP blocks
  - `CONFIG_PROC_FS`, `CONFIG_PERF_EVENTS`, `CONFIG_COMPAT`, `CONFIG_ACPI`, `CONFIG_HMM_MIRROR`, `CONFIG_VGA_SWITCHEROO`

Dependencies/integration:
- Includes additional Makefiles from `pm`, `display`, `ras`, `amdkfd`, `acp`; those export lists such as `AMD_POWERPLAY_FILES`, `AMD_DISPLAY_FILES`, `AMD_GPU_RAS_FILES`.
- Central integration point for per-generation IP implementations (`gfx_v*`, `sdma_v*`, `psp_v*`, `gmc_v*`, `umc_v*`, etc.) and board/SoC glue like `aldebaran.o` and `aldebaran_reg_init.o`.

Risks:
- Build composition is highly config-sensitive; missing list variables from included Makefiles would silently break link composition.
- Large unconditional object list increases coupling: edits to shared headers can fan out across many ASIC generations.
- Ordering matters for some generated/linked subsystems, but the Makefile provides little inline rationale.

Study notes:
- Treat this as the driver’s subsystem map: reset, memory, display, firmware, RAS, KFD, ACP, and per-ASIC files are all enumerated here.
- The presence of `aldebaran.o`, `aldebaran_reg_init.o`, `amdgpu_aca.o`, `amdgpu_acp.o`, `amdgpu_acpi.o`, and `amdgpu_amdkfd.o` shows these files are built into the main module, not separate kernel modules.
