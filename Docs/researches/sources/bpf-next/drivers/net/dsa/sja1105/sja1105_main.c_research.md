# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_main.c

Source group: `group-002376-735ff7cf043f`
Grouped report: `Docs/researches/groups/group-002376-735ff7cf043f_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_main.c`
Purpose: main DSA driver body for probe/setup/teardown and most runtime switch behavior: static table initialization, bridge/VLAN/FDB handling, dynamic MAC/VLAN/FDB updates, policing, CBS, mirroring, management-route TX, phylink integration, and reset/reload orchestration.

Important symbols/configuration: `sja1105_static_config_load` rebuilds all static tables via helpers such as `sja1105_init_mac_settings`, `_mii_settings`, `_static_fdb`, `_static_vlan`, `_l2_lookup_params`, `_l2_forwarding`, `_l2_policing`, `_general_params`, `_avb_params`; `sja1105_static_config_reload` preserves runtime state across reset and re-syncs PTP/TAS/CBS; FDB ops split by generation (`sja1105et_fdb_add/del`, `sja1105pqrs_fdb_add/del`); bridge/VLAN methods update static tables plus dynamic tables; `sja1105_switch_ops` is the driver’s exported DSA vtable; probe validates chip ID against DT and registers PTP/MDIO/devlink/tag_8021q.

Dependencies: depends heavily on all companion units: SPI transport, dynamic config, PTP, MDIO, TAS, flower, VL helpers, DSA/phylink/of APIs, and chip description in `priv->info`. Runtime synchronization uses `fdb_lock`, `mgmt_lock`, `dynamic_config_lock`, and `ptp_data.lock`.

Integration role: this is the coordinator. It converts Linux DSA/switchdev/phylink requests into either dynamic reconfiguration writes or full static-config rebuild/reload cycles, while keeping software shadow tables authoritative.

Risks: many features require static reloads, so any caller touching those paths implicitly resets the switch. The driver keeps software mirrors of mutable hardware state (`static_config.tables`, MAC speed overrides, flood bitmaps, policer/CBS state), so divergence between shadow state and hardware is a core failure mode. Several operations ignore return values in void callbacks (`sja1105_bridge_stp_state_set`, mirror delete path), so failures may only surface indirectly.

Study notes: read this file as the feature map. The static table init helpers show intended default topology and policy. `sja1105_static_config_reload` is especially important because it explains why the driver backs up runtime state and how it preserves PHC continuity across resets.
