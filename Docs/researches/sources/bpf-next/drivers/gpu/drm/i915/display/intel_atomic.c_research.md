# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_atomic.c

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_atomic.c`
- Purpose: Intel-specific atomic state plumbing layered on top of DRM atomic helpers for connectors and CRTCs.
- Important symbols: connector property hooks `intel_digital_connector_atomic_get_property()`, `..._set_property()`, `..._check()`; state duplication/allocation/freeing via `intel_digital_connector_duplicate_state()`, `intel_crtc_duplicate_state()`, `intel_atomic_state_alloc()`, `intel_atomic_state_free()`, `intel_atomic_state_clear()`; utility queries `intel_connector_needs_modeset()`, `intel_any_crtc_needs_modeset()`, `intel_atomic_get_crtc_state()`, `intel_atomic_get_digital_connector_state()`.
- Dependencies/config: uses DRM atomic core, Intel-specific connector/crtc state wrappers, DP tunnel refcount helpers, global state cleanup, HDCP atomic checks, and color blob management.
- Integration role: this is foundational state-management code for the display driver. It creates/clones Intel-specific atomic state objects, marks mode changes when connector properties change, and resets transient flags used by later hardware programming stages.
- Risks: correctness depends on preserving DRM helper invariants and reference counts. Notable fragile areas are property-blob lifetime, DP tunnel refs, and clearing transient flags in `intel_crtc_duplicate_state()` / `intel_atomic_state_clear()`.
- Study notes: this file does not program hardware; it defines what later stages can trust about atomic state object lifetimes and dirty flags.
