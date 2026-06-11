# Research: sources/bpf-next/drivers/net/ethernet/altera/altera_tse_main.c

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/altera/altera_tse_main.c`
- Purpose: main platform driver for TSE, covering probe/remove, MDIO bus setup, phylink integration, MAC reset/init, NAPI RX/TX servicing, DMA ring management, and netdev operations.
- Important symbols: `tse_open()`, `tse_shutdown()`, `tse_start_xmit()`, `tse_rx()`, `tse_tx_complete()`, `altera_tse_probe()`, `alt_tse_phylink_ops`, and the two `altera_dmaops` instances for SGDMA/MSGDMA.
- Dependencies: device tree resources/properties, DMA APIs, NAPI, phylink/PCS (`lynx_pcs` via `mdio_regmap`), and backend-specific DMA implementations from `altera_sgdma.h` / `altera_msgdma.h`.
- Integration role: this is the glue layer joining platform resources, MAC register programming, PHY/PCS discovery, DMA backend dispatch, and the Linux networking lifecycle.
- Risks: `free_skbufs()` frees RX/TX buffer contents but only `kfree`s `tx_ring`, so `rx_ring` appears leaked on shutdown/error; the `phylink_of_phy_connect()` failure path jumps to `tx_request_irq_error` and frees only `rx_irq`, leaving `tx_irq` allocated; `priv->hash_filter` is forcibly reset to `0`, effectively disabling the DT-controlled hash multicast path; `tse_set_rx_mode_hashfilter()` sets promiscuous mode but never visibly clears it.
- Study notes: read the open/shutdown path together with the DMA vtable, then follow `tse_poll()` and `altera_isr()` to understand the interrupt-to-NAPI handoff; phylink callbacks are minimal and mostly update speed/duplex bits in `command_config`.
