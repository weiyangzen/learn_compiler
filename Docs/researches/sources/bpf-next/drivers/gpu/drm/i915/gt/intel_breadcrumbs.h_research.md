# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_breadcrumbs.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_breadcrumbs.h`
- Purpose: public API for breadcrumb lifecycle, parking/unparking, request attachment/cancellation, and debug printing.
- Important symbols: `intel_breadcrumbs_{create,free,reset}`, `intel_breadcrumbs_{park,unpark}`, `intel_engine_signal_breadcrumbs()`, `i915_request_enable_breadcrumb()`, `intel_context_remove_breadcrumbs()`, `intel_breadcrumbs_get/put()`.
- Dependencies: `intel_breadcrumbs_types.h`, `irq_work`, kref, and engine/request/context forward declarations.
- Integration role: callers in engine PM, request, and interrupt paths use this header to manage completion signaling infrastructure.
- Risks: inline park/unpark mutates `active`; misuse can leave IRQs armed or parked incorrectly.
- Study notes: pair with `intel_breadcrumbs_types.h` for structure layout and with the `.c` file for synchronization semantics.
