# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_crtc.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_crtc.c`
- Purpose: Main MDP5 CRTC implementation with atomic plane staging, mixer/CTL pipeline setup, source-split handling, cursor support, commit/vblank/PP_DONE synchronization, and scanout timing queries.
- Important symbols: `struct mdp5_crtc` carries IRQs, completion, cursor state, and mixer lock; `mdp5_crtc_atomic_check()` sorts visible planes by `normalized_zpos`, assigns stages, requests right mixer if needed, and marks command-mode planes dirtyfb-sensitive; `blend_setup()` converts plane alpha/blend modes into LM registers and CTL blend tables; `crtc_flush_all()` gathers flush bits from all visible planes and mixers; `mdp5_crtc_wait_for_commit_done()` switches between PP_DONE and vblank-based waits.
- Dependencies/integration: Deeply integrated with CTL manager, mixer assignment/release helpers, encoder-provided interface mode, plane flush helpers, runtime PM, MSM GEM for legacy LM cursors, and DRM vblank/atomic core.
- Risks: old LM cursor API is kept alongside cursor planes and is explicitly deprecated; pipeline assignment is stateful and order-dependent; command-mode completion depends on PP_DONE IRQ registration and completion reinit timing.
- Study notes: Source split is decided both by plane topology (`r_hwpipe`) and by mode width exceeding `hw_cfg->lm.max_width`. Cursor ROI logic supports negative coordinates by cropping inside the cursor image.
