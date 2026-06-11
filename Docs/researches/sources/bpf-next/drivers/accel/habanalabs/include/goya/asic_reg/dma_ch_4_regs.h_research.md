# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_4_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_4_regs.h`
Auto-generated register map for DMA channel 4, same `DMA_CH` prototype as channel 3. It exposes the same functional groups: configuration, error/completion writeback, LDMA source/destination/size/commit, status capture, read/write rate limiting, and a multi-axis TDMA configuration area.

The address block is shifted to `0x421000`, matching `mmDMA_CH_4_BASE` in `goya_blocks.h`. Integration role is the same as channel 3: a per-engine MMIO definition aggregated by `goya_regs.h`. Risks are identical: hardware-facing macro names are fixed ABI, split high/low address programming is error-prone, and the large repeated TDMA register set invites off-by-one mistakes in dimension indexing. Study note: the identical layout across channels implies software can often parameterize by base address rather than special-case channel number.
