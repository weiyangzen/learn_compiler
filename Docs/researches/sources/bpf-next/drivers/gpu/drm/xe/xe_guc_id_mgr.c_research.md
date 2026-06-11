# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_id_mgr.c

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_id_mgr.c`
Purpose: bitmap-based GuC context-ID allocator, similar in shape to the doorbell manager but with explicit tracking of `used` count and PF-oriented high-ID reservations. Important symbols: `xe_guc_id_mgr_init()`, `idm_reserve_chunk_locked()`, `find_last_zero_area()`, locked fast paths for submission, and unlocked PF range APIs. Dependencies/integration: DRM managed cleanup, `submission_state.lock`, Linux bitmap iteration helpers, and GuC constants like `GUC_ID_MAX`; this manager provisions GuC context IDs for submission and VF assignment. Risks/study notes: PF reservations prefer the highest available contiguous range to leave low IDs for regular submission; release correctness is assertion-checked only in debug builds, so production relies on callers honoring ownership.
