# Research: sources/bpf-next/drivers/net/ethernet/broadcom/sb1250-mac.c

Source group: `group-002418-06c08590ed7e`
Grouped report: `Docs/researches/groups/group-002418-06c08590ed7e_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/sb1250-mac.c`
- Purpose: separate older Broadcom SiByte on-chip Ethernet driver, not GENET-based. It implements its own MAC/DMA/ring logic, MDIO bit-banging, interrupt/NAPI handling, and PHY management for SB1250/BCM1x80-class SoCs.
- Important symbols/configuration: `struct sbmac_softc` and `struct sbmacdma` hold MAC/DMA state; `CONFIG_SBMAC_COALESCE` gates interrupt coalescing module parameters; `sbdma_*` functions manage ring descriptors and packet enqueue/dequeue; `sbmac_mii_{read,write}` manually drive MDIO via register bit toggling; `sbmac_channel_start()/stop()` program the controller and DMA engines.
- Dependencies: SiByte architecture headers and register definitions (`asm/sibyte/*`), libphy/mdiobus, Linux netdev/NAPI APIs, and raw MMIO accessors.
- Integration role: standalone platform driver (`sbmac_driver`) for a different Broadcom Ethernet block. It shares the broad subsystem role of a MAC driver but not the GENET runtime structures or register model.
- Risks: uses `virt_to_phys` and raw descriptor programming rather than the generic DMA API; RX/TX assume contiguous buffers and older cacheline-alignment constraints; queue backpressure and restart behavior are simpler than modern drivers; stats are updated directly in `dev->stats`.
- Study notes: focus on `sbmac_init()`, `sbmac_open()`, `sbdma_add_{rcv,tx}buffer()`, `sbdma_rx_process()`, and `sbmac_mii_probe()`. This file is useful as a contrast to GENET: older hardware model, manual MDIO, and much thinner abstraction layers.
