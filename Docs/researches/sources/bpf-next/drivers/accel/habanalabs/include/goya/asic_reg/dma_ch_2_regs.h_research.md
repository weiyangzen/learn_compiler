# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_2_regs.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_2_regs.h`
- Purpose: auto-generated MMIO addresses for Goya DMA channel 2.
- Important symbols: same register sequence as channels 0 and 1, rooted at base `0x411000`.
- Integration role: address bank for the third DMA channel instance; likely consumed by generic DMA code parameterized by channel base.
- Dependencies: like channel 1, this header needs either shared `DMA_CH` masks or a separate unseen mask file to become fully usable.
- Risks: repeated generated headers encourage generic code, but any code that hard-codes channel count or assumes contiguous bases should verify against the register map rather than only one file.
- Study notes: this file confirms at least three instances of the same DMA prototype in Goya and preserves the same TDMA/LDMA split as the earlier channels.
