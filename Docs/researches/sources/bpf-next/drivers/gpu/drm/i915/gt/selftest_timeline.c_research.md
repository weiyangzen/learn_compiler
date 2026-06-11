# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_timeline.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_timeline.c`
- Purpose: mixed mock and live selftests for timeline/HWSP allocation, sync tracking, breadcrumb wrap/recycle behavior, and GPU-side reads of HWSP values across wraps.
- Important symbols/configuration: `hwsp_page()`, `hwsp_cacheline()`, and `selftest_tl_pin()` support HWSP allocation tests. `mock_hwsp_freelist()` stresses non-overlapping cacheline allocation. `igt_sync()` and `bench_sync()` exercise `__intel_timeline_sync_set()` / `_is_later()`. Live tests use `checked_tl_write()`, `emit_ggtt_store_dw()`, `live_hwsp_engine()`, `live_hwsp_wrap()`, `live_hwsp_read()`, and rollover tests for kernel/user timelines.
- Dependencies: timelines, requests, HWSP GGTT mappings, mock devices/timelines, randomization, shmem-backed breadcrumbs, ring command emission, software fences, engine PM, and flush helpers.
- Integration role: validates both data-structure behavior (sync map, freelist, lookup cost) and hardware-visible breadcrumb semantics, especially around seqno wrap and HWSP recycling.
- Risks: wrap tests intentionally mutate `tl->seqno` close to `UINT_MAX`, rely on precise lock choreography (`switch_tl_lock()`), and stage delayed GPU reads across wraps; these paths are sensitive to request retirement ordering and HWSP reuse bugs.
- Study notes: `live_hwsp_read()` is the most subtle piece; it proves that a GPU-side read of a timeline’s HWSP remains coherent even if the timeline wraps before that read executes.
