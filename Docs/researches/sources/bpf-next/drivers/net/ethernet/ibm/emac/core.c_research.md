# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/core.c

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/core.c`
Purpose: main IBM PPC 4xx on-chip EMAC netdev driver. It owns probe/remove, netdev ops, RX/TX datapath, PHY/MDIO handling, link state work, ethtool/ioctl support, and coordination with MAL, ZMII, RGMII, and TAH helper blocks.

- Important symbols: `emac_probe/remove`, `emac_open/close`, `emac_configure`, `emac_reset`, `emac_init_phy`, `emac_start_xmit`/`emac_start_xmit_sg`, `emac_poll_rx`, `emac_poll_tx`, `emac_irq`, `emac_ethtool_ops`, `emac_netdev_ops`/`emac_gige_netdev_ops`. Static globals `busy_phy_map`, `emac_boot_list`, and `emac_phy_map_lock` drive PHY-ID allocation and probe ordering.
- Configuration and HW behavior: heavily device-tree driven via properties like `mal-device`, `*-channel`, `phy-address`, `phy-map`, `*-fifo-size*`, `*-device`, `max-frame-size`, `clock-frequency`, `phy-handle`; feature bits are derived from `compatible` strings and booleans such as `has-inverted-stacr-oc` and `has-new-stacr-staopc`. Compile-time behavior depends on `CONFIG_IBM_EMAC_*` and `CONFIG_PPC_DCR_NATIVE`.
- Dependencies: register definitions from `emac.h`, runtime state from `core.h`, DMA/NAPI transport via `mal.*`, optional PHY bridge/control via `zmii.*`, `rgmii.*`, checksum assist via `tah.*`, PHY abstraction via `phy.*`, and Linux OF/MDIO/netdev/ethtool APIs.
- Integration role: this is the orchestrator. Probe waits for helper platform devices, registers a MAL “commac”, maps EMAC registers, attaches optional bridge/TAH blocks, discovers/attaches PHY, then exposes one Linux netdev. RX/TX completion is polled through MAL callbacks; EMAC IRQ only updates error stats.
- Risks: RX/TX paths intentionally skip `dma_unmap_*` for mapped descriptors based on 4xx DMA semantics; portability outside this assumption would be dangerous. Reset/link flows are complex and feature-gated, with clock-source workarounds and partial-reset logic to avoid TX hangs. `busy_phy_map` is global, not per-ASIC. Several timeout loops busy-wait in microseconds. Multiframe RX assembly and SG TX descriptor accounting are error-prone areas.
- Study notes: follow the lifecycle `probe -> emac_init_config -> emac_wait_deps -> mal_register_commac -> emac_init_phy -> register_netdev`, then `open -> emac_configure -> enable MAL/EMAC`, then NAPI/MAL callbacks for steady-state RX/TX. The jumbo-MTU path (`emac_change_mtu`/`emac_resize_rx_ring`) is central for understanding runtime reconfiguration.
