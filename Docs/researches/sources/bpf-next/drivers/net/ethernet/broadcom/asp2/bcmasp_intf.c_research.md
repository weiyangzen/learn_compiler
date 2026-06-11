# Research: sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp_intf.c

Source group: `group-002398-15ef66195ca1`
Grouped report: `Docs/researches/groups/group-002398-15ef66195ca1_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp_intf.c`
- Purpose: per-interface datapath and netdevice implementation for ASP 2.0. It handles open/stop, TX/RX DMA setup, NAPI polling, PHY connect/link adjustment, multicast/unicast filter programming, suspend/resume per netdev, and low-level UMAC/RGMII control.
- Important symbols/configuration: `bcmasp_open()/bcmasp_stop()` manage buffer allocation, clock enable, interface init/deinit, and PHY attachment. `bcmasp_xmit()` builds TX descriptors and optional hardware checksum offload command headers. `bcmasp_rx_poll()` consumes descriptor entries that point into a streaming DMA ring buffer, copies into page-pool-backed SKBs, and GRO-submits them. `bcmasp_adj_link()` synchronizes UMAC speed/duplex/pause bits from phylib.
- Dependencies: depends on shared core helpers from `bcmasp.c`, register maps in `bcmasp.h`/`bcmasp_intf_defs.h`, phylib/fixed-link OF helpers, DMA API, page-pool, NAPI, and checksum helpers.
- Integration role: this is the actual netdev backend for each port created by the platform driver. Shared core sets up interfaces and resources; this file makes each one behave like a Linux Ethernet NIC.
- Risks: RX path copies from the shared DMA ring into fresh SKB memory instead of zero-copy page reuse, so performance depends on copy cost. TX DMA error recovery rewinds local bookkeeping but simply drops the SKB. PHY interface handling includes an explicit quirk that “reverses” some `phy_interface_t` meanings for compatibility, which is easy to misunderstand. Suspend/resume reinitializes the netif with `phy_connect` skipped on resume.
- Study notes: the RX design is unusual: hardware DMAs packet bytes into a contiguous “RBUF_4K” region and emits descriptors containing buffer addresses into that region. Also note the distinction between powering down internal EPHY (`bcmasp_ephy_enable_set`) and disabling external RGMII mode (`bcmasp_rgmii_mode_en_set`).
