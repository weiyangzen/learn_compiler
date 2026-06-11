# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_reg.h

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_reg.h`
- Purpose: register/bitfield definitions for non-display PSB blocks, mainly SGX/2D engine/BIF/power-management registers.
- Important symbols: SGX event/status registers (`PSB_CR_EVENT_*`), BIF fault bits, 2D command block encodings (`PSB_2D_*`), clock gating, reset bits, and power-management constants.
- Dependencies/integration: used by interrupt handling and likely rendering/memory-management code elsewhere; in the provided subset it directly supports SGX fault handling and interrupt masking in `psb_irq.c`.
- Risks: raw hardware packet/register definitions are easy to misuse; many masks rely on paired `*_SHIFT` and `*_CLRMASK` conventions rather than type-safe helpers.
- Study notes: split mentally into SGX control, BIF/MMU fault reporting, 2D blit packet layout, and power-management constants.
