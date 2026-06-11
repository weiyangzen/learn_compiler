# Research: sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_dma.c

Source group: `group-002634-11f2744ff1c7`
Grouped report: `Docs/researches/groups/group-002634-11f2744ff1c7_research.md`

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_dma.c`
- Purpose: DMA-engine register operations for SXGBE channel/ring setup, start/stop control, interrupt decode, RX watchdog programming, and TSO enablement.
- Important symbols: `sxgbe_dma_init()`, `sxgbe_dma_channel_init()`, queue/channel start-stop helpers, `sxgbe_tx_dma_int_status()`, `sxgbe_rx_dma_int_status()`, `sxgbe_dma_rx_watchdog()`, and exported `sxgbe_dma_ops`.
- Dependencies: `sxgbe_reg.h` for register fields, `sxgbe_common.h` for stats/error enums, and `sxgbe_desc.h` for descriptor size.
- Integration role: this is the DMA backend used through `priv->hw->dma`; higher-level code should not touch ring/channel MMIO directly.
- Risks: `sxgbe_dma_channel_init()` appears to write the RX tail pointer value into `SXGBE_DMA_CHA_RXDESC_LADD_REG()` instead of a tail-pointer register, which is worth checking against the register map; interrupt-status handlers mix summary and cause handling assumptions that could miss combined conditions.
- Study notes: understand this file together with the descriptor header and whatever queue-management logic lives in `sxgbe_main.c`; the register writes here establish ring base, ring length, and enable interrupts.
