# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_ttm.c

Source group: `group-001792-ab09d1815d36`
Grouped report: `Docs/researches/groups/group-001792-ab09d1815d36_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_ttm.c`
Main TTM/memory-management backend for Radeon BOs: initializes VRAM/GTT managers, implements eviction/move policy, defines custom `ttm_tt` handling (`struct radeon_ttm_tt`), supports userptr pinning, and exposes debugfs views for VRAM/GTT/page-pool state. Key hooks are collected in `radeon_bo_driver` and registered by `radeon_ttm_init`.

Dependencies are extensive: DRM TTM core, DMA mapping, PRIME SG helpers, Radeon GART bind/unbind, copy rings for accelerated moves, and AGP-specific fallbacks. Risks/study points: `radeon_ttm_backend_bind` ignores the return value of `radeon_ttm_tt_pin_userptr`, userptr pinning requires `current->mm == usermm`, accelerated moves may downgrade to multihop via TT or memcpy, and debugfs GTT reads rely on live `gart.pages`.
