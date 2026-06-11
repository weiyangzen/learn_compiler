# Research: sources/bpf-next/drivers/net/ethernet/xscale/ixp4xx_eth.c

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/ethernet/xscale/ixp4xx_eth.c`
- Purpose/integration: OF-based Intel IXP4xx Ethernet MAC/NPE driver; programs MAC registers, allocates descriptor pools and queue-manager queues, exchanges control messages with NPE firmware, integrates PHYLIB, and optionally attaches RX/TX PTP timestamps from the IXP46x timer block.
- Important symbols/config: queue topology macros (`TX_QUEUE`, `RXFREE_QUEUE`, `TXDONE_QUEUE`), descriptor format `struct desc`, per-port state `struct port`, NPE message protocol (`struct msg`, `NPE_*` commands), global MDIO bus helpers, and netdev operations including `ndo_hwtstamp_{get,set}`.
- Dependencies/study notes: depends on IXP4xx NPE/QMGR subsystems, OF phandles (`intel,npe-handle`, `queue-rx`, `queue-txready`, optional `mdio` child), PHYLIB, DMA pools/mapping, and optional `ptp_ixp46x`; RX/TX completion is split between NAPI (`eth_poll`) and QMgr IRQ callbacks.
- Risks: MDIO ownership is global but `ixp4xx_eth_remove()` unconditionally calls `ixp4xx_mdio_remove()`, so multi-port/shared-MDIO teardown looks fragile; `ixp4xx_do_change_mtu()` assigns `msg.byte2 = chunks << 8` / `msg.byte3 = chunks << 8`, which is suspicious for 8-bit fields; timestamp matching only handles PTPv1 over IPv4/UDP, so hardware timestamp support is intentionally narrow.
