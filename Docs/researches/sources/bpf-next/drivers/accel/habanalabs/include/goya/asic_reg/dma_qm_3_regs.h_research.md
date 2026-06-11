# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_3_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_3_regs.h`
Register map for DMA queue manager 3 at base `0x418000`. Structure is unchanged from earlier QMAN instances: global control/status, producer queue, completion queue, CP programming, fences, and buffer inspection.

The file’s purpose is purely ABI definition for the fourth DMA QMAN instance. Dependencies and integration are the same as other QM reg headers, via `goya_regs.h` and `goya_blocks.h`. Risks: repeated large macro sets make copy/paste or lookup mistakes easy when correlating engine number to MMIO address; visible aliasing in `goya_masks.h` only covers some QM1-4 fields, not the whole block. Study note: compare the base with `dma_ch_3_regs.h`; QM and DMA channel for the same engine are adjacent but separate blocks.
