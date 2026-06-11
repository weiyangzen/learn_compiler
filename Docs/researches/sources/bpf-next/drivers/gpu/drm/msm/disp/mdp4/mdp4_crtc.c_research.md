# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_crtc.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_crtc.c`
- Purpose: MDP4 CRTC implementation, including mode programming, plane-to-mixer routing, vblank/error IRQ handling, page-flip completion, and legacy hardware cursor support.
- Important symbols: `struct mdp4_crtc` tracks overlay/DMA routing, pending flip/cursor work, and IRQ hooks; `crtc_flush()` builds overlay flush masks from attached planes; `blend_setup()` programs stage alpha ops; `update_cursor()` swaps cursor BOs from vblank IRQ context; `mdp4_crtc_wait_for_flush_done()` waits on overlay flush register clear.
- Dependencies/integration: Uses MDP4 register helpers from `mdp4_kms.h`, DRM atomic helpers, `msm_gem` pinning, and `mdp_irq_*` registration. Plane routing depends on `mdp4_plane_pipe()`.
- Risks: several TODO/XXX markers (`atomic_check`, property handling elsewhere, fixed plane-stage mapping); cursor updates depend on IRQ timing because most cursor registers are not double-buffered; `complete_flip()` ignores its `file` argument.
- Study notes: Two independent pending paths exist: page flips and cursor updates. Vblank IRQ drains both, while error IRQ simply re-flushes. Fixed overlay-stage mapping (`idxs[]`) is central to how MDP4 mixes planes.
