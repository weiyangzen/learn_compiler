# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_tdf.h

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_tdf.h`
- Purpose: declares the display-side transient-data-flush hook for Xe2+ caching coherency requirements.
- Important symbols: `intel_td_flush(struct intel_display *display)`.
- Configuration detail: under `I915`, the function is an inline no-op; otherwise it is externally defined.
- Integration role: gives display flip/update code a place to request cache flushes when display surfaces may have been rendered with transient L3:XD caching modes.
- Risks: the conditional no-op means call sites must rely on build/platform selection rather than runtime behavior; misunderstanding the `#ifdef I915` split could cause someone to assume flushing always happens.
- Study notes: this header is purely declarative, but its comment captures the intended coherency contract: display engine is not coherent with CPU/GPU caches, so software must flush before scanout-visible flips.
