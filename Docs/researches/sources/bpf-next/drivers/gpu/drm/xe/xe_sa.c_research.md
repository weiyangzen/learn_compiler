# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sa.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sa.c`
- Purpose: suballocator manager over a pinned BO, with optional shadow BO support.
- Important symbols: `__xe_sa_bo_manager_init()`, `xe_sa_bo_swap_shadow()`, `xe_sa_bo_sync_shadow()`, `__xe_sa_bo_new()`, `xe_sa_bo_flush_write()`, `xe_sa_bo_sync_read()`.
- Dependencies/integration: wraps DRM suballoc manager over Xe BOs, handles iomem vs normal mappings, and optionally maintains a swap-able shadow buffer.
- Risks: shadow mode requires external locking via `swap_guard`. I/O-memory-backed managers need explicit CPU<->GPU sync copies; normal mappings rely on direct CPU pointer.
- Study notes: this is a reusable allocation primitive for firmware/batch/context backing stores.
