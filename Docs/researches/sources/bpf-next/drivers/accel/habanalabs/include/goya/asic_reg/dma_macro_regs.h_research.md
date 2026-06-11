# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_macro_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_macro_regs.h`
Register offsets for the `DMA_MACRO` block, which appears to centralize DMA address-range filtering/routing and access regulation. It exposes 16 LBW range mask/base slots, 8 HBW range slots with split high/low words, global read/write enable and credit registers, SRAM busy, and RAZWI-related observability/status registers.

The key symbols are the dense window from `mmDMA_MACRO_LBW_RANGE_HIT_BLOCK` through `mmDMA_MACRO_RAZWI_HBW_RD_ID`, rooted at `0x4B0000`. Integration is explicit in `goya_blocks.h` via `mmDMA_MACRO_BASE` and in `goya_regs.h` via direct inclusion. Risks: the block mixes narrow LBW and split HBW addressing models, so software must not assume homogeneous field widths; range slot numbering matters and is not self-describing here. Study note: read together with `dma_macro_masks.h`; the regs file gives placement, the masks file gives field interpretation.
