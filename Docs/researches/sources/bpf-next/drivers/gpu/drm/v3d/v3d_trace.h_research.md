# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_trace.h

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_trace.h`
- Purpose: defines V3D tracepoints for submit ioctls, hardware submission, IRQ completion, CPU jobs, cache cleaning, and reset events.
- Important symbols: `TRACE_EVENT` blocks for `v3d_submit_cl_ioctl`, `v3d_submit_cl`, `v3d_*_irq`, `v3d_submit_tfu_ioctl`, `v3d_submit_tfu`, `v3d_submit_csd_ioctl`, `v3d_submit_csd`, `v3d_submit_cpu_ioctl`, `v3d_cpu_job_begin/end`, `v3d_cache_clean_begin/end`, `v3d_reset_begin/end`.
- Dependencies/configuration: standard Linux tracepoint machinery (`tracepoint.h`, `define_trace.h`), `TRACE_SYSTEM v3d`, and enum/type visibility from included headers.
- Integration role: instrumentation layer used by scheduling and submit paths for debugging/performance analysis without changing core control flow.
- Risks: trace field layouts become tooling ABI in practice; enum-backed fields like `enum v3d_cpu_job_type` should stay stable enough for consumers.
- Study notes: device identity is consistently recorded as `dev->primary->index`; `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE v3d_trace` are set for out-of-line generation.
