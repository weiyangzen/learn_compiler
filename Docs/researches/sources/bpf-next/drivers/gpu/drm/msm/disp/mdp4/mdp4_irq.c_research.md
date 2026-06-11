# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_irq.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_irq.c`
- Purpose: MDP4 IRQ mask programming, shared error handling, IRQ install/uninstall, top-level IRQ dispatch, and vblank enable/disable hooks.
- Important symbols: `mdp4_set_irqmask()` programs clear/enable registers; `mdp4_irq()` reads enabled status, clears it, dispatches registered `mdp_irq` handlers, and notifies DRM vblank per CRTC; `mdp4_irq_error_handler()` optionally dumps DRM state under rate limit.
- Dependencies/integration: Bridges MDP4 register space to generic `mdp_irq_*` / `mdp_dispatch_irqs()` infrastructure and DRM vblank core.
- Risks: assumes status clear-on-write semantics are correct for `REG_MDP4_INTR_CLEAR`; vblank delivery depends on each CRTC exposing the right mask via `mdp4_crtc_vblank()`.
- Study notes: This file is the common IRQ plumbing for all MDP4 display blocks; per-CRTC and per-encoder handlers are registered elsewhere.
