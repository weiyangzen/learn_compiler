# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bcm63xx_enet.c

Source group: `group-002399-b35058c8b5cb`
Grouped report: `Docs/researches/groups/group-002399-b35058c8b5cb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bcm63xx_enet.c`

Purpose: Combined driver for BCM63xx integrated Ethernet MAC and BCM63xx switch-backed Ethernet (`enetsw`) variants. It handles MDIO, DMA rings, NAPI, MIB stats, PHY/phylib integration, switch-port polling, ethtool, and shared register-space setup.

Important symbols/configuration:
- Module parameter: `copybreak` controls RX copy-vs-build threshold.
- Shared MMIO bases: `bcm_enet_shared_base[3]` for DMA/global register blocks shared across devices.
- MAC path helpers: `enet_*`; switch path helpers: `enetsw_*`; shared DMA helpers: `enet_dma_*`, `enet_dmac_*`, `enet_dmas_*`.
- MDIO: `do_mdio_op`, `bcm_enet_mdio_*`, switch MDIO helpers `bcmenet_sw_mdio_*`.
- RX/TX core: `bcm_enet_refill_rx`, `bcm_enet_receive_queue`, `bcm_enet_tx_reclaim`, `bcm_enet_poll`, `bcm_enet_start_xmit`.
- MAC device lifecycle: `bcm_enet_open/stop`, `bcm_enet_hw_preinit`, `bcm_enet_probe/remove`.
- Switch device lifecycle: `bcm_enetsw_open/stop`, `swphy_poll_timer`, `bcm_enetsw_probe/remove`.
- Stats/ethtool: `bcm_enet_gstrings_stats`, `bcm_enetsw_gstrings_stats`, deferred MIB update work, per-device ethtool ops.
- Registration: shared pseudo-driver plus two platform drivers in `drivers[]`.

Dependencies:
- Platform data driven: `bcm63xx_enet_platform_data`, `bcm63xx_enetsw_platform_data`, BCM63xx-specific register headers and IUDMA definitions.
- Kernel subsystems: phylib, generic MII ioctl, NAPI, DMA coherent memory, timers, workqueues, clocks, platform bus.
- Uses both direct PHY attachment and manual switch-port polling depending on variant.

Integration role:
- Provides two related netdev implementations over shared BCM63xx hardware blocks: a regular MAC-facing Ethernet device and an internal-switch-facing CPU port device.
- The “shared” platform driver exists solely to map common register windows before the functional drivers probe.

Risks:
- Very stateful open/stop sequences with many allocations and partial unwinds; error handling must stay aligned across MAC and switch variants.
- RX refill/deferred timer path can repeatedly rearm under memory pressure; interactions with NAPI and stop paths are delicate.
- DMA ownership and reclaim rely on explicit barriers and descriptor bit shifts (`dma_desc_shift`), making SoC-specific platform data correctness critical.
- Switch link handling is polled, not interrupt-driven, and depends on `used_ports[]` metadata plus internal/external PHY heuristics.
- Stats handling differs by variant: MAC counters are accumulated with deferred work and self-clearing MIB reads, while switch stats are read live into stored fields.

Study notes:
- Separate the file mentally into three parts: common MAC driver, switch driver, shared-register bootstrap.
- Track `struct bcm_enet_priv`; almost every subsystem feature is represented there.
- The platform data contract is essential here; many behavioral choices are not auto-discovered.
