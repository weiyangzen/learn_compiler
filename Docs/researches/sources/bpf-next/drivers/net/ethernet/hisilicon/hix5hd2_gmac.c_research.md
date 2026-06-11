# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hix5hd2_gmac.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hix5hd2_gmac.c`
- Purpose: platform Gigabit MAC driver for Hix5HD2/related SoCs with four DMA descriptor queues and optional scatter-gather/TSO capability.
- Important symbols: register/descriptor macros for RX/TX BQ/FQ/RQ queues; `hix5hd2_hw_init()`/`hix5hd2_port_enable()` bring up hardware; `hix5hd2_rx_refill()`/`hix5hd2_rx()` and `hix5hd2_xmit_reclaim()`/`hix5hd2_net_xmit()` implement datapath; `hix5hd2_init_hw_desc_queue()` plus optional `hix5hd2_init_sg_desc_queue()` allocate descriptor memory; embedded MDIO bus ops handle PHY access.
- Dependencies/integration: platform driver using clocks, resets, OF MDIO/PHY, NAPI, DMA coherent descriptor rings, and device match data to set `HW_CAP_TSO`; selected by `HIX5HD2_GMAC`.
- Risks/study notes: descriptor/ring pointers are read from hardware registers rather than maintained purely in software; SG mode depends on match-data capability and fills a separate SG descriptor ring; open/close repeatedly connect/disconnect PHY and toggle clocks, so lifecycle sequencing is important.
