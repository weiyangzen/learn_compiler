# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ads.c

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ads.c`
- Builds and populates the GuC ADS blob: static headers plus dynamic regions for MMIO regsets, golden LRCs, workaround KLVs, capture lists, UM queues, and private firmware data.
- Key mechanics are layout/size calculators (`guc_ads_*_offset/size()`), init/populate stages (`xe_guc_ads_init()`, `xe_guc_ads_init_post_hwconfig()`, `xe_guc_ads_populate_minimal()`, `xe_guc_ads_populate()`, `xe_guc_ads_populate_post_load()`), and per-feature populators like `guc_mmio_reg_state_init()`, `guc_waklv_init()`, and `guc_capture_prep_lists()`.
- Integration role is the memory contract handed to GuC firmware via GGTT addresses. Risks are phase coupling to hwconfig/engine fusing, strict size accounting against a preallocated BO, and silent degradation paths when capture/KLV buffers are too small or features are conditionally omitted.
