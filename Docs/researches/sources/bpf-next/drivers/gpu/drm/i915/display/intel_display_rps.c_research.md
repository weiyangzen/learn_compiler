# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rps.c

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rps.c`
- Purpose: ties display activity to RPS/GPU-frequency behavior. The main path, `intel_display_rps_boost_after_vblank()`, attaches a waitqueue callback that boosts RPS if a fence is still not started by the next vblank wakeup.
- Important details: it depends on DRM vblank refs/waitqueues, `dma_fence`, parent RPS hooks, and display IRQ helpers; `intel_display_rps_mark_interactive()` mirrors interactive state into `intel_atomic_state`, while the `ilk_*` helpers enable/disable/handle `DE_PCU_EVENT`. Risks/study notes: the wait object self-frees in the callback, so the wake path owns cleanup; boosting is gated to platforms with parent RPS support and display version >= 6.
