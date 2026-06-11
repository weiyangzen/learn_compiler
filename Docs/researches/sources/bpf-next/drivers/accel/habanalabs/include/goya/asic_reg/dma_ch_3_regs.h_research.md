# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_3_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_3_regs.h`
Auto-generated register map for Goya DMA channel 3 (`DMA_CH` prototype). It defines MMIO offsets for basic LDMA transfers (`LDMA_SRC/DST_ADDR_*`, `LDMA_TSIZE`, `COMIT_TRANSFER`), completion/error reporting (`ERRMSG_*`, `RD_COMP_*`, `WR_COMP_*`), status snapshots (`STS0..4`, `*_STS`), rate limiting, and a larger TDMA programming window with per-dimension ROI/stride/start-offset registers for source and destination.

Important symbols are the channel-specific offsets rooted at the `0x419000` range; the TDMA block starts at `mmDMA_CH_3_TDMA_CTL` and spans multiple ROI slots `0..4`. Integration is through inclusion by [goya_regs.h], and the absolute base relationship is visible in `goya_blocks.h` (`mmDMA_CH_3_BASE = 0x7FFC419000ull`). Risks: this file is pure ABI surface, so renaming or “fixing” typos like `COMIT_TRANSFER` would break consumers; 64-bit addresses are split across `_LO/_HI`, so caller code must assemble/program them correctly; all semantics beyond names must come from hardware docs or driver code not shown here. Study note: compare this against channel 4 and note it is structurally identical except for base offsets.
