# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_sys_mgr.c

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_sys_mgr.c`
- Purpose: implements a simple TTM system-memory manager for TT placements.
- Important symbols: `xe_ttm_sys_node` wraps `ttm_range_mgr_node`; `xe_ttm_sys_mgr_new()` allocates a synthetic resource with `start = XE_BO_INVALID_OFFSET`, `xe_ttm_sys_mgr_del()` frees it, and `xe_ttm_sys_mgr_init()` sizes the manager from `si_meminfo()`.
- Dependencies/integration: uses TTM manager hooks, `drmm_add_action_or_reset()` for cleanup, and marks the manager as `use_tt = true`; this is the backing manager for `XE_PL_TT`.
- Risks/study notes: the manager does not maintain a real address-space allocator; it mostly tracks usage and relies on TTM semantics. Debug callback intentionally does nothing because debugfs access would otherwise need PM-runtime wrapping.
