# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_trace.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_trace.h`
- Purpose: tracepoint definitions for object lifecycle, VMA binds, evictions, requests, waits, contexts, and optional low-level engine/GUC events.
- Important symbols/config: numerous `TRACE_EVENT`/`DEFINE_EVENT` blocks, especially `i915_request_*`, `intel_context_*`, `i915_gem_*`, plus low-level tracepoint stubs compiled out when `CONFIG_DRM_I915_LOW_LEVEL_TRACEPOINTS` is disabled.
- Dependencies/integration: consumes many core i915 types and fields directly; `CREATE_TRACE_POINTS` is instantiated separately in `i915_trace_points.c`.
- Risks: tracepoint payloads read live fields that may be racy by design; comments note some of that. Any field/layout changes in core structs can silently break trace usefulness or compileability.
- Study notes: this file doubles as lightweight observability documentation for request/context state transitions.
