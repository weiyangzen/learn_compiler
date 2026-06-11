# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_overlay.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_overlay.c`
Purpose: implements legacy overlay plane control through command streamer requests, frontbuffer tracking, and register backing storage. Key symbols: `struct i915_overlay`, request helper `alloc_request()`, state transitions `i915_overlay_on()/continue()/off()`, old-frame release helpers, fb pin/lookup helpers, setup/cleanup, and exported `i915_display_overlay_interface`. Dependencies/integration: uses RCS command emission (`MI_OVERLAY_*`), `i915_active` completion tracking, frontbuffer invalidation/flip, GGTT-mappable register storage, and some i830-specific clock-gating workarounds. Risks/study notes: correctness depends on asynchronous flip retirement and careful ownership of `vma`/`old_vma`; interrupt recovery and “wait for overlay flip” flows are forward-progress sensitive.
