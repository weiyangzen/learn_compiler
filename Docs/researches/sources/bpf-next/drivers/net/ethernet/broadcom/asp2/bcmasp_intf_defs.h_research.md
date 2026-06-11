# Research: sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp_intf_defs.h

Source group: `group-002398-15ef66195ca1`
Grouped report: `Docs/researches/groups/group-002398-15ef66195ca1_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp_intf_defs.h`
- Purpose: per-interface register map and sizing constants for UMAC, RGMII, TX/RX DMA engines, and descriptor/ring geometry used by `bcmasp_intf.c`.
- Important symbols/configuration: defines UMAC registers/counters (`UMC_*`), RGMII control bits, TX SPB and RX EDPKT register blocks, and ring constants `NUM_4K_BUFFERS`, `RING_BUFFER_SIZE`, `DESC_RING_COUNT`, `DESC_SIZE`, `DESC_RING_SIZE`.
- Dependencies: included by the ASP core and ethtool/interface implementation files; relies on generic kernel bit macros.
- Integration role: this file is the hardware-addressing companion to `bcmasp.h`, but scoped to per-port/per-channel blocks rather than shared core blocks.
- Risks: hardware layout is encoded as arithmetic macros over `port` and `channel`, so misuse of interface numbering will directly target wrong MMIO windows. Constants such as `DESC_RING_COUNT` and `RING_BUFFER_SIZE` shape DMA memory footprint and queue depth.
- Study notes: `UMAC2FB_CFG_DEFAULT_EN` explains how the RX path gets packets from UniMAC into the filter/buffer pipeline. `RX_EDPKT_CFG_CFG0_RBUF_4K` plus `RX_EDPKT_CFG_CFG0_EFRM_STUF` match the RX assumptions in `bcmasp_rx_poll()` about 4K streaming buffers and the 2-byte hardware alignment pad.
