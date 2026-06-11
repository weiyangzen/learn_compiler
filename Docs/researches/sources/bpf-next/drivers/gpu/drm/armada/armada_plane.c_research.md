# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_plane.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_plane.c`
- Purpose: shared plane math plus primary plane implementation for Armada.
- Important symbols: `armada_drm_plane_calc()` computes per-plane DMA addresses/pitches, `armada_drm_plane_atomic_check()` precalculates source/destination packed fields and interlace handling, and primary-plane atomic update/disable functions program graphics registers.
- Dependencies/integration: uses DRM atomic helpers, framebuffer format metadata, and Armada register queue helpers. The computed state fields are consumed later through macros from `armada_plane.h`.
- Risks: interlaced mode handling rejects odd destination Y coordinates and halves vertical geometry; mistakes here would corrupt field addressing. `drm_fb_to_armada_fb(new_state->fb)->fmt > CFG_420` is a hidden palette/power-down decision encoded as a numeric format comparison.
- Study notes: source/destination geometry is cached into packed `u32` fields during `atomic_check`, so the update path is mostly a diff-and-emit pass.
