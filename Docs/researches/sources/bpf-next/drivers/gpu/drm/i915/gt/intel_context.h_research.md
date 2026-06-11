# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context.h`
- Purpose: exports the intel-context API plus many inline helpers for state flags, pinning, timeline locking, power transitions, and scheduling properties.
- Important symbols: `intel_context_pin/unpin`, `intel_context_lock_pinned()`, `intel_context_enter/exit`, `intel_context_timeline_lock()`, `intel_context_is_*` flag helpers, `intel_context_ban()/revoke()`, `intel_context_clock()`.
- Dependencies: context/engine/timeline/ring/request types, PM helpers, trace macros, and bitops/lockdep.
- Integration role: main call surface used across GT code to manipulate context state without touching struct internals directly.
- Risks: many semantics are encoded as inline flag checks/setters; misuse of child/parent helpers or timeline-lock nesting can break invariants silently.
- Study notes: this header is the best map of context state machine bits and the intended public contract around pinning and scheduling.
