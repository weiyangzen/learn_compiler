# Research: sources/bpf-next/drivers/gpu/drm/amd/display/Kconfig

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/Kconfig`
Purpose: Kconfig menu for AMD display engine features under AMDGPU.

Important symbols/configuration:
- `DRM_AMD_DC` enables the “new display engine”; defaults `y` with architecture/compiler guards and selects `CEC_*`, `SND_HDA_COMPONENT`, and conditionally `DRM_AMD_DC_FP`.
- `DRM_AMD_DC_FP` gates floating-point support needed by DCN-based SoCs.
- `DRM_AMD_DC_SI` enables DC for Southern Islands when both `DRM_AMDGPU_SI` and `DRM_AMD_DC` are set.
- `DEBUG_KERNEL_DC` and `DRM_AMD_SECURE_DISPLAY` add debug KGDB and secure-display features.

Dependencies:
- Heavily conditioned on `DRM`, `DRM_AMDGPU`, arch support, Clang restrictions, `DEBUG_FS`, `KGDB`, and kernel FPU support.

Integration role:
- Controls whether the display subtree and FPU-dependent pieces, including `amdgpu_dm`, are compiled and which optional features become reachable.

Risks:
- The compiler/architecture guard on `DRM_AMD_DC` is a functional build constraint, not just preference; enabling it incorrectly can trigger stack blowups per the help text.
- `DRM_AMD_SECURE_DISPLAY` is debugfs-dependent, so feature availability is tied to a debug-oriented config.

Study notes:
- This file is the authoritative build-time feature matrix for the AMD display subsystem in this subset.
