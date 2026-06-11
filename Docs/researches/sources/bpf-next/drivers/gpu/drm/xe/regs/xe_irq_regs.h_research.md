# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_irq_regs.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_irq_regs.h`
- Purpose: defines top-level GPU interrupt registers, identity decoding, per-engine masks, and reserved interrupt bits.
- Important symbols: `GFX_MSTR_IRQ`, `GT_INTR_DW(x)`, enable/mask registers, `INTR_IDENTITY_REG(x)` field extractors, and common engine event bits like `GT_CONTEXT_SWITCH_INTERRUPT`.
- Dependencies: `regs/xe_reg_defs.h` for VF tagging and field helpers.
- Integration role: shared register vocabulary for interrupt enablement, decode, and masking across main GT, GuC/GSC, engines, and VF-visible paths.
- Risks: comments note `1900xx` VF accessibility changes after version 12.50; keeping `XE_REG_OPTION_VF` “for simplicity” means consumers must still know platform behavior. Engine bit layouts are dense and overloaded by engine class.
- Study notes: read this as three layers: master summary bits, per-dword engine summaries, and per-source mask/identity decode.
