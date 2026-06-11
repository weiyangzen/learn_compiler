# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_buf.c

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_buf.c`
- Implements a reusable GuC buffer cache on top of the suballocator (`xe_sa_manager`) so callers can stage small KLV/request/response payloads without allocating bespoke BOs.
- Important APIs are `xe_guc_buf_cache_init[_with_size]()`, `xe_guc_buf_reserve()`, `xe_guc_buf_from_data()`, `xe_guc_buf_flush()`, `xe_guc_buf_sync_read()`, and `xe_guc_cache_gpu_addr_from_ptr()`.
- Integration role is utility infrastructure used by higher-level GuC features like opt-in KLV submission and policy updates; the main risk is that callers must respect reserve/release and cache size limits or they get invalid buffer refs.
