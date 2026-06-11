# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_trace.h

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_trace.h`
- Purpose: defines display trace events for pipe enable/disable, flip/CRC/underrun, watermark programming, plane/scaler updates, FBC, vblank work, pipe update timing, and frontbuffer activity.
- Important details: it depends on the kernel tracepoint framework plus display helpers like `intel_crtc_get_vblank_counter()` and `intel_get_crtc_scanline()`; `TRACE_SYSTEM` is selected as `i915` or `xe`, and compile-time assertions lock the fixed four-pipe format string to `I915_MAX_PIPES`. Risks/study notes: trace fast-assign blocks execute nontrivial reads on hot paths, the format model assumes pipes A-D, and the standard `TRACE_INCLUDE_PATH`/`define_trace.h` pattern means include path correctness matters for build integration.
