# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch-ethtool.c

Source group: `group-002450-87eda60c6db1`
Grouped report: `Docs/researches/groups/group-002450-87eda60c6db1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch-ethtool.c`
- Purpose: ethtool support for DPAA2 Ethernet switch ports.
- Important symbols: `dpaa2_switch_port_ethtool_ops` exposes link settings, stats, and MAC stats; `dpaa2_switch_ethtool_counters` lists DPSW port counters; `dpaa2_switch_ethtool_get_stats` combines switch-port counters with DPMAC stats when a MAC exists.
- Dependencies/configuration: depends on switch core types from `dpaa2-switch.h`, DPSW MC APIs, phylink when the switch port is PHY-backed, and the shared `dpaa2_mac_*` helpers.
- Integration role: mirrors the standalone Ethernet driver’s ethtool surface but for switch ports, using DPSW link configuration for non-PHY ports and delegated phylink ops for PHY ports.
- Risks: link-setting changes temporarily disable the switch interface; MAC stats are conditional because a switch port may not have an associated DPMAC; firmware API version lookup failure downgrades only the displayed FW version.
- Study notes: compare with `dpaa2-ethtool.c` to see what functionality is shared at the MAC layer versus what is specific to DPNI versus DPSW objects.
