# Research: sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_mtl.c

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_mtl.c`
Purpose: implements the SXGBE MTL operation table: queue enable/disable, FIFO sizing, queue-to-DMA mapping, ETS/RAA mode selection, flow-control thresholds, and TX/RX threshold/store-and-forward programming.

- Important symbols/config: `sxgbe_mtl_init()`, `sxgbe_mtl_set_{tx,rx}fifosize()`, `sxgbe_set_{tx,rx}_mtl_mode()`, and exported `sxgbe_get_mtl_ops()`.
- Dependencies: MMIO accessors, MTL register/bit macros from `sxgbe_mtl.h` and `sxgbe_reg.h`.
- Integration role: this is the concrete backend behind `priv->hw->mtl`, invoked from `sxgbe_main.c` during open, threshold adjustment, and queue shutdown.
- Visible risks: most setters OR in mode/FIFO bits without clearing prior field contents first, so repeated reprogramming can accumulate stale TTC/RTC/FIFO encodings; this matters because `sxgbe_main.c` dynamically bumps thresholds from interrupt context.
- Study notes: RX dynamic DMA mapping is hardcoded by blasting `RX_QUEUE_DYNAMIC` into three map registers, and store-and-forward is represented differently for TX (`SXGBE_MTL_SFMODE`) and RX (`SXGBE_RX_MTL_SFMODE`).
