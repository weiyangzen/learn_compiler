# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_2_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_2_regs.h`
Register offsets for DMA queue manager 2, again the same `QMAN` register layout translated to base `0x410000`. It exposes the same global, PQ, CQ, CP, fence, and debug-buffer register families.

Its integration role is straightforward: one per-DMA-engine QMAN definition aggregated through `goya_regs.h` and anchored by `goya_blocks.h`. Risks are the same as QM1: software likely assumes field compatibility with QM0 because only QM0 masks are visible here. Study note: the regular `0x8000` spacing between DMA QM blocks in `goya_blocks.h` helps confirm the hardware tiling pattern.
