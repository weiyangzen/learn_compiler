# Research: sources/bpf-next/include/drm/drm_atomic_state_helper.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_atomic_state_helper.h`
- Purpose: helper prototypes for reset/duplicate/destroy operations on atomic sub-states: CRTCs, planes, connectors, private objects, and bridges.
- Important symbols: paired low-level and convenience helpers such as `__drm_atomic_helper_crtc_state_reset()` vs `drm_atomic_helper_crtc_reset()`, equivalent plane/connector helpers, TV-specific connector reset/check helpers, private-object state helpers, and bridge atomic-state helpers (`drm_atomic_helper_bridge_duplicate_state`, `drm_atomic_helper_bridge_reset`, `drm_atomic_helper_bridge_destroy_state`).
- Dependencies: only includes `linux/types.h` and forward-declares the DRM types, keeping this header lightweight for broad inclusion.
- Integration role: driver implementations of `reset`, `atomic_duplicate_state`, and `atomic_destroy_state` callbacks typically delegate to these helpers, especially when the driver subclasses a standard state structure but wants core-consistent base-field handling.
- Risks: these are lifecycle primitives; incorrect pairing between duplicate/destroy/reset hooks leaks references or corrupts base state. Bridge helpers are specifically for atomic-capable bridges, so using them on non-atomic bridges would violate the model implied by `drm_bridge_funcs.atomic_*`.
- Study notes: this header is intentionally declaration-only. Its value is in showing the standard lifecycle split: allocate/reset current state at init, duplicate for transactions, destroy uncommitted or old state after swap.
