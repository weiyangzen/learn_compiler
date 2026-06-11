# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_stats.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_stats.h`
- Purpose: inline helpers for execlists engine-busyness accounting.
- Important symbols: `intel_engine_context_in()`, `intel_engine_context_out()`.
- Dependencies: engine stats layout from `intel_engine.h`, seqcount, IRQ-save sections, `ktime_get()`.
- Integration role: updates per-engine active nesting and cumulative runtime totals used for PMU/stats reporting.
- Risks: assumes writer serialization outside these helpers; misuse of nesting (`active`) would skew accounting or trip `GEM_BUG_ON`.
- Study notes: short but important for understanding how engine-level runtime differs from per-context runtime tracked elsewhere.
