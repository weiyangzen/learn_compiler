# Research: sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx.c

Source group: `group-002373-61ecee5b3fed`
Grouped report: `Docs/researches/groups/group-002373-61ecee5b3fed_research.md`

## `sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx.c`
- Purpose: main DSA driver for MaxLinear MxL862xx switches. It exposes switch, bridge, VLAN, FDB/MDB, MDIO/PHY relay, ethtool stats, and lifecycle hooks through `struct dsa_switch_ops`, backed by a firmware command API over MDIO.
- Important symbols/configuration:
  - `MXL862XX_API_{READ,WRITE,...}` wrap `mxl862xx_api_wrap()` with fixed struct sizing.
  - EVLAN/VLAN-filter policy is encoded by `enum mxl862xx_evlan_action`, `struct mxl862xx_evlan_rule_desc`, and the static rule tables `ingress_aware_final`, `vid_accept_standard`, `vid_accept_egress_unaware`.
  - `mxl862xx_setup_drop_meter()` allocates one shared zero-rate meter and then overrides CBS/EBS to `0` through raw register writes, making flood blocking a hard drop.
  - Per-port configuration is centralized in `mxl862xx_set_bridge_port()`, which programs bridge membership, learning, flood metering, EVLAN blocks, and VLAN Filter blocks together.
  - Stats use delayed polling (`MXL862XX_STATS_POLL_INTERVAL`) plus per-port accumulators in `mxl862xx_stats_poll()` and `mxl862xx_get_stats64()`.
- Dependencies:
  - Linux DSA, phylink, MDIO, switchdev, ethtool RMON/mac stats APIs.
  - Private firmware ABI/types from `mxl862xx-api.h`, `mxl862xx-cmd.h`, `mxl862xx-host.h`, and state from `mxl862xx.h`.
- Integration role:
  - `mxl862xx_probe()` allocates `dsa_switch`, initializes work items, calls `mxl862xx_host_init()`, and registers the switch as an `mdio_driver`.
  - `mxl862xx_setup()` performs reset/firmware-ready polling, computes per-port EVLAN/VF budgets, sets up the drop meter, starts stats work, and registers a child MDIO bus for PHY access.
  - Port lifecycle is split across `port_setup`, `port_teardown`, `port_enable/disable`, bridge/VLAN callbacks, and asynchronous host-flood work.
- Risks:
  - VLAN add/del and VLAN-filtering changes only restore software state on failure; comments explicitly accept no full hardware rollback.
  - EVLAN/VF/bridge allocations are mostly never freed during normal teardown; the code relies on a future full-chip reset to reclaim hardware state.
  - `mxl862xx_port_setup()` accepts FID leakage if standalone bridge setup fails after allocation.
  - `phylink_mac_ops` callbacks are empty, so any MAC-side link-mode programming must happen elsewhere or not at all.
  - EVLAN rule ordering is correctness-critical; the comments explain that misordering would corrupt 802.1Q traffic.
- Study notes:
  - The driver uses a per-port VLAN Filter block for VID membership and EVLAN mainly for PVID insertion/tag stripping.
  - CPU ports are VLAN-transparent here: SP tag + DSA tagging identify traffic, so CPU EVLAN is intentionally disabled.
  - `mxl862xx_wait_ready()` treats successful `CFGGET` as the real firmware-readiness test, not just version visibility.
