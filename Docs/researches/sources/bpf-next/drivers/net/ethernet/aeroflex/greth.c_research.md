# Research: sources/bpf-next/drivers/net/ethernet/aeroflex/greth.c

Source group: `group-002381-fa7a03f14b22`
Grouped report: `Docs/researches/groups/group-002381-fa7a03f14b22_research.md`

## `sources/bpf-next/drivers/net/ethernet/aeroflex/greth.c`
- Purpose: platform/Open Firmware Ethernet driver for Aeroflex Gaisler GRETH MACs, supporting both 10/100 and gigabit-capable variants with different DMA models.
- Important symbols/config: module params `greth_debug`, `macaddr[]`, and `greth_edcl` shape logging, MAC override, and EDCL link behavior. Register access is abstracted by `GRETH_REG*` macros. Runtime capability flags (`gbit_mac`, `multicast`, `edcl`, `mdio_int_en`) are derived from hardware control bits during probe.
- Core data path: `greth_init_rings()` allocates coherent descriptor rings and either fixed DMA buffers (10/100) or per-skb DMA mappings (gigabit). TX uses `greth_start_xmit()` for copy-based 10/100 and `greth_start_xmit_gbit()` for scatter/gather gigabit. RX similarly splits into `greth_rx()` and `greth_rx_gbit()`. Interrupts only disable IRQs and schedule NAPI; actual cleanup and receive work runs in `greth_poll()`.
- Dependencies/integration: integrates with platform/OF probing, PHYLIB (`mdiobus_*`, `phy_connect_direct()`), DMA mapping, NAPI, ethtool, and netdev APIs. `greth_of_probe()` resets hardware, discovers capabilities, initializes MDIO, allocates rings, sets MAC address from module param/OF/SPARC idprom, configures feature flags, and registers the netdev.
- Variant split: the non-gigabit path uses persistent RX/TX bounce buffers and memcpy-based transmit/receive handling; the gigabit path supports SG and checksum offload and rotates skb-backed DMA mappings through the rings.
- Risks/study notes: the driver mixes very old OF/platform patterns (`of_ioremap`, `platform_device` resources, global `macaddr[]` incrementing) with newer NAPI/PHYLIB conventions. Probe ordering is unusual because `register_netdev()` happens before `netif_napi_add()`. The two MAC modes differ enough that debugging requires identifying the `gbit_mac` branch first.
