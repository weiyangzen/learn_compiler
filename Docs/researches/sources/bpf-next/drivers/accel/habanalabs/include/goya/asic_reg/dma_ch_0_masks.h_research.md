# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_0_masks.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_0_masks.h`
- Purpose: auto-generated bitfield metadata for Goya DMA channel 0 registers, spanning both linear DMA and tensor DMA modes.
- Important symbols: `DMA_CH_0_CFG0/1` expose outstanding-depth and read-buffer sizing; completion/error message registers are plain 32-bit halves; `DMA_CH_0_COMIT_TRANSFER` packs completion enables, no-snoop, source/destination increment disables, memset mode, tensor mode, and a high 16-bit control field.
- Status/rate limiting: `STS0-4` report busy state and context/transaction counts; read/write rate limiter enable/token/saturation/timeout fields exist for both directions.
- TDMA coverage: many per-dimension source/destination ROI, size, valid-elements, start-offset, and stride registers (`0..4`) define multidimensional transfers; `TDMA_CTL_DTYPE` selects data type.
- Integration role: pairs with the channel-0 address header to let the driver encode DMA descriptors or debug channel state.
- Risks: the API surface is large and split into low/high address halves, which invites truncation bugs; `COMIT_TRANSFER` is misspelled in the hardware interface and must be used verbatim; TDMA setup is dimension-heavy and easy to misprogram.
- Study notes: `MEM_INIT_BUSY` exposes SRAM/BIST-style status bits, showing the block has initialization state beyond normal transfer control.
