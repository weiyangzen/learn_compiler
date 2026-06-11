# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_drv.h

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_drv.h`
- Purpose: shared etnaviv driver-private types, cross-module prototypes, and small helpers.
- Important symbols/configuration: `ETNAVIV_SOFTPIN_START_ADDRESS`, `struct etnaviv_file_private`, `struct etnaviv_drm_private`, submit/validation/buffer function prototypes, `size_vstruct()`, and `etnaviv_timeout_to_jiffies()`.
- Dependencies: DRM core/GEM/UAPI `drm/etnaviv_drm.h`, GPU scheduler, xarray, timing helpers.
- Integration role: central header connecting DRM-private state with GEM, GPU submission, MMU, and ioctl code.
- Risks: `etnaviv_timeout_to_jiffies()` translates monotonic absolute times to jiffies; callers must pass CLOCK_MONOTONIC-based deadlines, as documented.
- Study notes: `struct etnaviv_drm_private` shows the major shared resources: GPU array, command-buffer suballocator, MMU global, active contexts, GEM list, and flop-reset buffer.
