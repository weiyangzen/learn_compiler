# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_macro_masks.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_macro_masks.h`
Bitfield definitions for the `DMA_MACRO` block. Purpose is to describe how to pack/unpack individual control/status registers declared in `dma_macro_regs.h`: LBW/HBW range hit bits, range masks/base fields, read/write enable and credit values, and RAZWI-related valid/ID fields.

Important symbols are the paired `_SHIFT`/`_MASK` macros, especially the 26-bit LBW range fields, 50-bit HBW ranges split into `49_32` and `31_0`, and the credit widths (`0x3FF`). Dependencies are naming-coupled to `dma_macro_regs.h`; integration occurs through `goya_regs.h`, which includes both regs and masks. Risks: this header encodes field widths only, not valid programming sequences; some registers such as `DMA_MACRO_SRAM_BUSY` have no explicit field macros, so consumers must treat them carefully; HBW address ranges require multi-register assembly. Study note: this file is useful when reverse-mapping raw register dumps into meaningful fields.
