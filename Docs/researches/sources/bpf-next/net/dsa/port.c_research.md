# Research: sources/bpf-next/net/dsa/port.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/port.c`
- Purpose: per-port control plane for DSA, covering STP/MST state, enable/disable, bridge/LAG membership, VLAN filtering, host/fabric FDB/MDB/VLAN propagation, HSR, phylink, conduit migration, and tag_8021q notifications.
- Important symbols: `dsa_port_set_state`, `dsa_port_enable/disable`, `dsa_port_bridge_join/leave`, `dsa_port_lag_join/leave`, `dsa_port_vlan_filtering`, `dsa_port_change_conduit`, `dsa_shared_port_link_register_of`, `dsa_port_phylink_create`, `dsa_port_tag_8021q_vlan_add/del`.
- Dependencies/integration: drives `dsa_tree_notify`/`dsa_broadcast`, bridge/switchdev APIs, phylink, OF parsing, HSR helpers, user-netdev helpers, and driver ops in `ds->ops`.
- Behavior: maintains refcounted `dsa_bridge` and `dsa_lag` objects, syncs bridge attributes into hardware, manages standalone vs bridged VLAN filtering, migrates conduit-affined host/VLAN state, and validates shared-port firmware descriptions with an explicit compatibility whitelist for legacy DTs.
- Risks/study notes: several operations have multi-step rollback paths, especially conduit migration; global VLAN filtering can reject mixed bridge settings; bridge leave/reset logic is careful because bridge core does not emit every state transition DSA needs; the shared-port DT workaround table is explicitly legacy-only and important for bring-up analysis.
