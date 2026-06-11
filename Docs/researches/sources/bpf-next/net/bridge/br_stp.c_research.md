# Research: sources/bpf-next/net/bridge/br_stp.c

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_stp.c`
- Purpose: core STP state machine and bridge logic: root/designated port selection, BPDU reaction, topology change handling, carrier decisions, and STP timer/ageing parameter updates.
- Important symbols/config: `br_set_state()`, `br_root_selection()`, `br_designated_port_selection()`, `br_transmit_config()`, `br_received_config_bpdu()`, `br_received_tcn_bpdu()`, `br_port_state_selection()`, `br_set_hello_time()`, `br_set_max_age()`, `br_set_ageing_time()`, `br_set_forward_delay()`, `__br_set_topology_change()`.
- Dependencies/integration/risk notes: integrates with switchdev offload (`switchdev_port_attr_set()`), MST (`br_mst_set_state()`), multicast port enable/disable, FDB ageing, and netlink notifications. Most helpers require the bridge lock, and state changes have side effects far beyond STP itself, especially on ageing time and link carrier.
