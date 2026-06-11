# Research: sources/bpf-next/sound/soc/amd/acp/chip_offset_byte.h

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/chip_offset_byte.h`
- Purpose: register-offset header for ACP IP blocks.
- Important symbols: ATU/PTE registers, external interrupt register macros parameterized by `chip->rsrc`, audio buffer DMA registers, HS/BT/I2S TDM registers, and WOV/PDM registers.
- Dependencies/integration: used by DMA, PDM, interrupt, and byte-counter code paths throughout the ACP stack.
- Risks: mixes chip-relative macros with fixed absolute offsets like `ACP_HS_*`; correctness depends on each caller knowing which style applies.
- Study notes: `ACP_I2S_REG_ADDR()` folds in `chip->rsrc->irqp_used * irq_reg_offset`, which is why the same logical buffer register names can work across revisions.
