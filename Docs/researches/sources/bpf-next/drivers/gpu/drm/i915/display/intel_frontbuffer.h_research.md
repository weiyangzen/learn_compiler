# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_frontbuffer.h

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_frontbuffer.h`
Defines frontbuffer object shape, operation-origin enum, bit layout per pipe/plane, and inline wrappers for invalidate/flush. Important symbols: `INTEL_FRONTBUFFER()`, `INTEL_FRONTBUFFER_ALL_MASK()`, `struct intel_frontbuffer`, and the atomic-bit based tracking model. Study note: this is the conceptual glue between GEM objects and display-side cache/refresh invalidation.
