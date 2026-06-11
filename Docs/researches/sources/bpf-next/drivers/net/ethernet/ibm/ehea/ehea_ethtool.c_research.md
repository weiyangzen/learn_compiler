# Research: sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_ethtool.c

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_ethtool.c`
Implements ethtool operations for link settings, driver info, debug level, and private stats.

- Purpose: bridges `struct ehea_port` state to ethtool’s `get/set_link_ksettings`, stats, and driver metadata.
- Important symbols: `ehea_get_link_ksettings`, `ehea_set_link_ksettings`, `ehea_nway_reset`, `ehea_ethtool_stats_keys`, `ehea_set_ethtool_ops`.
- Dependencies: `ehea_sense_port_attr()` and `ehea_set_portspeed()` from the core/hypervisor path; standard ethtool conversion helpers.
- Integration role: userspace control/inspection entrypoint for negotiated speed, duplex, autoneg, message level, and per-port-resource counters.
- Risks: unsupported speed cases map through a local `u32 speed` variable and fall back to an invalid sentinel path; correctness depends on `port->port_speed` being one of the expected constants. Stats expose only aggregated software counters, not full hardware stats.
- Study notes: the stats table is fixed-size and assumes `EHEA_MAX_PORT_RES == 16`, matching the 16 `"PRx free_swqes"` keys.
