# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context_param.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context_param.h`
- Purpose: trivial parameter helper for per-context watchdog timeout configuration.
- Important symbols: `intel_context_set_watchdog_us()`.
- Dependencies: `intel_context.h`.
- Integration role: isolates a tiny configurable field write behind an API.
- Risks: no validation is done here; callers must ensure timeout policy is sensible.
- Study notes: shows that watchdog configuration is just stored on the context, not acted on here.
