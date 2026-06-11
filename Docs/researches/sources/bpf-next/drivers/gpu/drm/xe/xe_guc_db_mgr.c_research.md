# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_db_mgr.c

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_db_mgr.c`
Purpose: bitmap-based GuC doorbell allocator for bare metal, PF, and SR-IOV VF modes. Important symbols: `xe_guc_db_mgr_init()`, `dbm_reserve_chunk_locked()`, `xe_guc_db_mgr_reserve_range()`, `xe_guc_db_mgr_print()`, and teardown via `drmm_add_action_or_reset()`; it reuses `guc->submission_state.lock` as the allocator lock and treats `~0` as “all `GUC_NUM_DOORBELLS`”. Dependencies/integration: Linux bitmap APIs, DRM managed cleanup, GuC/GT/Xe container helpers, and debug printers; it is part of GuC submission resource provisioning, especially PF-to-VF partitioning. Risks/study notes: PF range reservations enforce contiguity plus a `spare` reserve, but single-ID and range paths share the same bitmap state; debug builds assert releases were previously reserved, and unclean shutdown logs remaining allocations.
