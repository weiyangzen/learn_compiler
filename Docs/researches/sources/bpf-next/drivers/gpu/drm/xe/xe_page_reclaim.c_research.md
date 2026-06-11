# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_page_reclaim.c

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_page_reclaim.c`
- Purpose: helper layer for page reclaim lists (PRLs), treated as an extension of TLB invalidation.
- Important symbols/configuration: `xe_page_reclaim_skip()` suppresses PRL work for null VMAs and PAT encodings with transient-display L3 policy; `xe_page_reclaim_create_prl_bo()` suballocates a GGTT-backed BO from the tile reclaim pool and copies the PRL entries into it; list lifecycle helpers initialize, allocate, and invalidate PRLs; completion handler delegates to `xe_guc_tlb_inval_done_handler()`.
- Dependencies/integration/risks: depends on PAT decoding, suballoc/SA BOs, tile reclaim pools, GT stats, and TLB invalidation fencing; PRLs are capped to one 4K page and invalidation semantics rely on `entries == NULL` / `num_entries == XE_PAGE_RECLAIM_INVALID_LIST`.
