# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_0_regs.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_0_regs.h`
- Purpose: auto-generated MMIO addresses for Goya DMA channel 0.
- Important symbols: address groups match the mask header exactly: config, error/completion mailboxes, LDMA src/dst/size, commit/status, rate limiting, TDMA control, five-dimensional src/dst ROI programming, and `MEM_INIT_BUSY`.
- Integration role: the raw-address half of the DMA channel 0 programming model; software combines these offsets with `dma_ch_0_masks.h`.
- Dependencies: tightly coupled to `dma_ch_0_masks.h`; names are intentionally parallel.
- Risks: because the register file is long and repetitive, off-by-one copy/paste bugs are a real maintenance hazard when mirrored into driver code or tests.
- Study notes: the base address is `0x401000`, and the TDMA region starts at `0x401100`, which is a useful split when skimming dumps.
