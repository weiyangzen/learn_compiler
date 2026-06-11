# Research: sources/bpf-next/net/bridge/br_vlan.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/br_vlan.c`
Purpose: core bridge VLAN lifecycle and datapath logic for bridge masters and bridge ports: add/delete/flush VLANs, ingress/egress admission, stats, default PVID handling, bridge-binding state propagation, and RTNL/netlink plumbing.

Important symbols/configuration: `br_vlan_rht_params` and `br_vlan_lookup()` back VLAN membership with `rhashtable`; `__vlan_add()` / `__vlan_del()` implement shared bridge-vs-port creation and teardown; `br_allowed_ingress()`, `br_allowed_egress()`, `br_handle_vlan()`, and `br_should_learn()` sit on the fast path; feature gates come from bridge options such as `BROPT_VLAN_ENABLED`, `BROPT_VLAN_STATS_ENABLED`, `BROPT_VLAN_STATS_PER_PORT`, `BROPT_MCAST_VLAN_SNOOPING_ENABLED`, `BROPT_MST_ENABLED`, and `BROPT_VLAN_BRIDGE_BINDING`.

Dependencies and integration: this file coordinates with switchdev (`br_switchdev_port_vlan_*`, `switchdev_port_attr_set`), 8021q helpers (`vlan_vid_add/del`), FDB management (`br_fdb_add_local`, `br_fdb_delete_by_port`), multicast per-VLAN contexts, MST state helpers, VLAN tunnel helpers, netdevice upper/lower relationships, and rtnetlink (`RTM_NEWVLAN`, `RTM_DELVLAN`, `RTM_GETVLAN` handlers).

Risks: rollback paths in `__vlan_add()` and protocol/default-PVID reconfiguration are intricate and stateful; reference-counted master VLANs plus RCU/free-percpu stats make lifetime bugs costly; ingress logic mutates skb tags and frees skb on failure, so callers must respect ownership; bridge-binding carrier propagation depends on upper VLAN device discovery and RTNL ordering.

Study notes: read this as three layers: datastore/lifetime (`rhashtable`, lists, refcounts), datapath admission/tag handling, then user control plane (`br_vlan_rtm_*`, notify/dump, bridge events). The bridge-vs-port duality and “master VLAN but not bridge entry” state are central concepts.
