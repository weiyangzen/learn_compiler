# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_page_dirty.c

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_page_dirty.c`
- Purpose: tracks CPU dirtied pages in guest-backed BOs and mediates synchronization between shared mappings and device resources.
- Important symbols: `struct vmw_bo_dirty` stores refcount, dirty range bounds, current tracking method, hysteresis counter, and a per-page bitmap; methods are `VMW_BO_DIRTY_PAGETABLE` and `VMW_BO_DIRTY_MKWRITE`.
- Core logic: pagetable scanning uses `clean_record_shared_mapping_range()` to harvest hardware dirty bits; mkwrite mode write-protects pages and records dirties in `vmw_bo_vm_mkwrite()`. Heuristics switch methods after repeated “too clean” or “too dirty” scans.
- Integration: `vmw_bo_dirty_transfer_to_res()` and `vmw_bo_dirty_clear[_res]()` move or clear dirty ranges for attached `vmw_resource`s; `vmw_bo_vm_fault()` blocks prefaulting across dirty resources by calling `vmw_resources_clean()`.
- Dependencies: DRM VMA nodes, TTM BO VM fault helpers, shared-mapping dirty/write-protect helpers, resource layer callbacks, and VM fault semantics.
- Risks/study notes: range math is page-based and subtle; `vmw_bo_dirty_transfer_to_res()` uses `res_end = max(res_end, dirty->end)`, so study that loop carefully when auditing correctness; fault path explicitly strips `FAULT_FLAG_ALLOW_RETRY` because `mkwrite()` handling is fragile.
