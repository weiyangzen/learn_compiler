# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_irq.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_irq.c`
- Purpose: MDP5 interrupt mask programming, global error IRQ handling, top-level IRQ dispatch, and vblank mask management with runtime PM protection.
- Important symbols: `mdp5_set_irqmask()`, `mdp5_irq_preinstall()/postinstall()/uninstall()`, `mdp5_irq()` top-half, and `mdp5_enable_vblank()/disable_vblank()`.
- Dependencies/integration: Uses runtime PM around register access, generic `mdp_irq` dispatch, and `mdp5_crtc_vblank()` masks for DRM vblank accounting.
- Risks: as with MDP4, correctness depends on per-CRTC vblank mask programming staying aligned with active interfaces/mixers; install/uninstall assume PM resume succeeds.
- Study notes: Compared with MDP4, the same overall IRQ pattern is retained but wrapped in PM runtime guards because MDP5 blocks may be powered off between operations.
