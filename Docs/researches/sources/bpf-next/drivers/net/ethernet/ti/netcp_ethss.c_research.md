# Research: sources/bpf-next/drivers/net/ethernet/ti/netcp_ethss.c

Source group: `group-002670-2f57ea5d4b16`
Grouped report: `Docs/researches/groups/group-002670-2f57ea5d4b16_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/netcp_ethss.c`
- Purpose: main TI Keystone NETCP Ethernet subsystem driver for multiple switch/port variants: 1G GBE v1.4, GBE NU/2U, and 10G XGBE. It owns probe/open/close/attach/remove, per-port link handling, ALE/VLAN/address programming, ethtool stats, and optional CPTS timestamp plumbing.
- Important symbols: variant ID/offset macros (`IS_SS_ID_*`, `GBE13_*`, `GBENU_*`, `XGBE10_*`); register-layout structs for each hardware generation; runtime state in `struct gbe_priv`, `struct gbe_slave`, `struct gbe_intf`; large `*_et_stats[]` tables that map ethtool strings to MMIO counter offsets; `keystone_ethtool_ops`; NETCP module descriptors `gbe_module` and `xgbe_module`.
- Dependencies/config: tightly coupled to `netcp.h` module APIs, `cpsw_ale` for switch table management, `cpts` for hardware timestamping, and sibling helpers `netcp_sgmii_*` / `netcp_xgbe_serdes_init`. Device tree properties used in visible code include `tx-channel`, `tx-queue`, `enable-ale`, `slave-port`, `link-interface`, `phy-handle`, `secondary-slave-ports`, and optional `cpts`.
- Integration role: maps subsystem/switch/serdes MMIO resources, sizes per-variant stats arrays, creates the ALE and CPTS instances, opens a shared TX pipe, attaches per-netdev slave ports, and maintains a periodic timer for link polling plus stats accumulation.
- Risks: variant-specific register offset setup is manual and easy to break; stats on v1.4 depend on switching visible counter banks before reads; reset/config paths use polling and raw MMIO sequencing with little failure reporting; secondary-port PHY hookup has suspicious control flow because the early `mac_phy_link` gate only tracks SGMII/XGMII while the later attach loop also handles RGMII, and the selected `phy_mode` is derived from the last iterated `slave`.
- Study notes: follow the lifecycle `gbe_probe` -> `set_*_priv` -> `gbe_attach` -> `gbe_open` -> timer/ethtool hooks, then study how `init_slave()` populates per-variant register offsets to make the generic `GBE_REG_ADDR()` macro work.
