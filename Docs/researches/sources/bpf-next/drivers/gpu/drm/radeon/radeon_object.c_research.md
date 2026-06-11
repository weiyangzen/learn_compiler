# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_object.c

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_object.c`
- Purpose: Radeon GEM/TTM buffer-object implementation: creation/destruction, placement policy, pin/unpin, CPU mapping, tiling/surface-register management, VRAM eviction, move notification, page-fault handling, BO-list validation for submissions, and fence attachment.
- Important symbols/configuration: `radeon_bo_create` selects TTM type and placement while sanitizing WC/UC flags per bus/architecture/family quirks; `radeon_ttm_placement_from_domain` builds placement arrays from Radeon domains; `radeon_bo_pin_restricted` enforces visible-VRAM/max-offset constraints; `radeon_bo_list_validate` performs command-submission placement with a dynamic “bytes moved” threshold; `radeon_bo_get_surface_reg/check_tiling` manage hardware surface registers for tiled VRAM BOs.
- Dependencies/integration/risk notes: integrates deeply with TTM, DRM GEM/prime, DMA-resv fencing, VM invalidation, and ASIC-specific surface registers. Notable risks are platform-specific cacheability restrictions, visible-VRAM constraints during faults, prime-shared BO migration rules, and heuristics that trade placement optimality for submission-time stability under VRAM pressure.
