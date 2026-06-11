# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/netc_blk_ctrl.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/netc_blk_ctrl.c`
- Purpose: platform pre-initialization driver for NETC blocks on i.MX94/i.MX95: programs NETCMIX protocol selection, IERB fields, timer routing, MDIO PHY addresses, performs IERB unlock/relock with warm reset, and populates child devices afterward.
- Important symbols/configuration: platform-specific `netc_devinfo` tables choose `imx95_*` or `imx94_*` init flows; `netc_get_link_mii_protocol()` maps `phy-mode` to NETCMIX encoding; `netc_ierb_init()` handles PRB lock state and warm reset; i.MX95 init programs FAUXR/LDID layout and timer defaults, while i.MX94 init mainly routes ENETC-to-timer associations and PHY addresses; debugfs exposes PRB lock/state.
- Dependencies/integration: drives boot ordering for all NETC child devices via `of_platform_populate()` after block init; uses DT topology and PCI BDFs encoded in child `reg` properties; works with IERB/PRB/NETCMIX hardware blocks, not the PCI ENETC functions directly.
- Risks/study notes: this file is highly DT- and SoC-specific; many failures are fatal because later child probe depends on this pre-init; incorrect PHY address or timer mapping can silently misroute MDIO/PTP behavior; IERB locking is stateful and polled.
