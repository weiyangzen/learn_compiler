# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_query.c

Source group: `group-001691-8902e8071aac`
Grouped report: `Docs/researches/groups/group-001691-8902e8071aac_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_query.c`
- Purpose: implements `DRM_IOCTL_I915_QUERY`, returning structured capability/configuration blobs to userspace.
- Important symbols: `copy_query_item()` handles size negotiation and user-header validation; query handlers include topology (`query_topology_info`, `query_geometry_subslices`), engines (`query_engine_info`), OA perf configs (`query_perf_config*`), memory regions (`query_memregion_info`), hwconfig blob, and GuC submission version.
- OA/perf integration: perf-config queries read from `perf->metrics_idr`, support lookup by UUID or config ID, can return just register counts or full register/value arrays, and use `i915_perf_get_oa_config()` refcount helpers.
- Security/robustness details: heavy bounds and flag validation; `array_index_nospec()` is used on query dispatch and elsewhere; perf-config queries reject undersized buffers and preserve query-by-length semantics by writing back `item.length` with required size or error.
- Dependencies/integration: relies on SSEU topology helpers, engine enumeration, memory region inventory, GT hwconfig storage, GuC submission metadata, and UAPI query structs in `i915_drm.h`.
- Risks: user-pointer marshalling is dense and easy to get wrong; mixed “size negotiation” vs “copy full payload” semantics require careful callers; perf-config list building reallocates while racing against dynamic config changes and compensates by retrying until stable.
- Study notes: begin with `i915_query_ioctl()` dispatch, then inspect individual handlers. `query_perf_config_data()` is the closest link to the OA configuration machinery in `i915_perf.c`.
