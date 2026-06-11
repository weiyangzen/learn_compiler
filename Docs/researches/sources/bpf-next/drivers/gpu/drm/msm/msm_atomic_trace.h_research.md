# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_atomic_trace.h

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_atomic_trace.h`
- Purpose: tracepoint definitions for MSM atomic commit phases.
- Important symbols: `TRACE_EVENT` declarations for `msm_atomic_commit_tail_start/finish`, `msm_atomic_async_commit_start/finish`, `msm_atomic_wait_flush_start/finish`, and `msm_atomic_flush_commit`.
- Dependencies: Linux tracepoint infrastructure and the include-path convention via `TRACE_INCLUDE_PATH ../../drivers/gpu/drm/msm`.
- Integration role: low-overhead instrumentation consumed by `msm_atomic.c`.
- Risks: ABI is the tracepoint field layout; changing names/fields impacts tracing tools.
- Study notes: all events currently only expose `async` and/or `crtc_mask`, so trace granularity is intentionally coarse.
