# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_ttm.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_ttm.c`
Implements LSDC GEM/TTM buffer-object management: domain/placement selection, TT allocation/population, BO moves, pin/unpin, kmap/clear, kernel-pinned helpers, TTM init/fini, and debugfs exposure. Key integration points are `struct ttm_device_funcs lsdc_bo_driver`, `lsdc_bo_create*()`, and `lsdc_ttm_init()` against DRM GEM/TTM core plus `lsdc_device` VRAM/GTT accounting; study the domain transitions in `lsdc_bo_move()` and `lsdc_bo_evict_flags()`, and note visible risks such as hardcoded 512 MiB GTT, `lsdc_bo_clear()` ignoring `lsdc_bo_kmap()` failure, and GPU offsets being valid only for pinned non-SYSTEM BOs.
