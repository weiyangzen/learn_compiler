# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_uncore_trace.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_uncore_trace.h`
- Purpose: defines the `i915_reg_rw` trace event for MMIO reads/writes.
- Important symbols: `TRACE_EVENT_CONDITION(i915_reg_rw, ...)`, fields `val/reg/write/len`, and `TRACE_INCLUDE_PATH/FILE`.
- Dependencies/integration: used by uncore accessors to record traced MMIO traffic only when the `trace` argument is true.
- Risks/study notes: event records only register offset, width, direction, and value halves; it does not capture forcewake domain context or caller identity.
