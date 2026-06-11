# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_display.h

Source group: `group-001323-0134e17218b1`
Grouped report: `Docs/researches/groups/group-001323-0134e17218b1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_display.h`
- Purpose: small public header for shared display helpers and the display function-table call-through macros.
- Important symbols/config: macros like `amdgpu_display_page_flip(...)`, `amdgpu_display_page_flip_get_scanoutpos(...)`, `amdgpu_display_hpd_sense(...)`; prototypes for framebuffer creation, supported-domain selection, suspend/resume, panic scanout buffer access; ABM enum values `ABM_SYSFS_CONTROL` through `ABM_LEVEL_MAX`.
- Dependencies: `drm/drm_panic.h` plus `adev->mode_info.funcs` layout from the main driver headers.
- Integration role: provides the common interface used by other AMDGPU modules without exposing the internal details from `amdgpu_display.c`.
- Risks: the macros assume `adev->mode_info.funcs` entries are initialized and non-NULL; misuse before backend setup would fault.
- Study notes: this file is mostly indirection and constants; behavior lives in the `.c` file and backend `mode_info.funcs` implementations.
