# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_irq.h

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_irq.h`
- Purpose: public prototypes for gma500 IRQ/vblank helpers.
- Important symbols: install/uninstall hooks, vblank enable/disable/counter accessors, and pipestat toggles.
- Dependencies/integration: small interface layer consumed by other gma500 driver code; leaks `struct drm_psb_private` in function signatures without including its definition here.
- Risks: minimal on its own; correctness depends entirely on matching implementation semantics in `psb_irq.c`.
- Study notes: useful as the concise API surface for the interrupt subsystem.
