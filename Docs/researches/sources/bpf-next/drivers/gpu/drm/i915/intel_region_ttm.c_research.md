# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_region_ttm.c

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_region_ttm.c`
- Purpose: bridges i915 memory regions to TTM resource managers and converts TTM allocations into refcounted SG tables.
- Important symbols: `intel_region_ttm_device_init/fini()`, `intel_region_to_ttm_type()`, `intel_region_ttm_init/fini()`, `intel_region_ttm_resource_to_rsgt()`, and selftest-only `intel_region_ttm_resource_alloc()`.
- Dependencies/configuration: depends on TTM device/range manager APIs, i915 buddy manager wrappers, GEM free-object flushing, region metadata, and SG helpers.
- Integration role: provides the allocator backend for LMEM/system/mock regions that use TTM, including cleanup and standalone selftest allocation paths.
- Risks: teardown is intentionally conservative; if objects still reference the region after retries, the region is leaked rather than freed to avoid UAF. Mapping memory types into `TTM_PL_PRIV + instance` assumes bounded instance counts.
- Study notes: distinguish “device init” for the global TTM device from “region init” for per-region managers. The SG conversion path differs for range-manager vs buddy-manager backing.
