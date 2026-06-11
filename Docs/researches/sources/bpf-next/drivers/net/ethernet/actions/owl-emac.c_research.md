# Research: sources/bpf-next/drivers/net/ethernet/actions/owl-emac.c

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/actions/owl-emac.c`
- Purpose: full platform Ethernet MAC driver for Actions Semi Owl SoCs with DMA descriptor rings, NAPI, PHY/MDIO integration, suspend/resume, and multicast/setup-frame programming.
- Important symbols/config: ring helpers (`owl_emac_ring_*`), DMA mapping helpers, IRQ control (`owl_emac_irq_*`), MAC reset/control (`owl_emac_core_hw_reset()`, `owl_emac_core_sw_reset()`), TX/RX paths (`owl_emac_ndo_start_xmit()`, `owl_emac_rx_process()`), NAPI poller `owl_emac_poll()`, PHY plumbing `owl_emac_mdio_*()`, `owl_emac_phy_init()`, and workqueue-based recovery `owl_emac_reset_task()`.
- Dependencies: platform/MMIO/DMA APIs, clocks, reset controller, OF PHY/MDIO, NAPI, ethtool, and the register/descriptor contract in `owl-emac.h`.
- Integration role: `module_platform_driver(owl_emac_driver)` binds to DT compatible `"actions,owl-emac"`, allocates a `net_device`, maps registers, allocates coherent RX/TX rings, sets up IRQ/NAPI/PHY, and registers the interface.
- Risks: comments explicitly document MAC hardware bugs: CSR7 interrupt masking side effects, TX queue freezes, and uncleared TX descriptor OWN bits. Recovery relies on queue serialization, NAPI, and scheduled MAC reset work. Multicast filtering is limited to `OWL_EMAC_MAX_MULTICAST_ADDRS`, otherwise it falls back to pass-all-multicast.
- Study notes: this is architecturally very different from the 8390 files: descriptor DMA rather than remote DMA, per-device private state instead of global `ei_status`, managed resources (`devm_*`), and explicit PHY state synchronization.
