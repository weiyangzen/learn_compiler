# Research: sources/bpf-next/net/bridge/br_if.c

Source group: `group-004038-e537d431cf2d`
Grouped report: `Docs/researches/groups/group-004038-e537d431cf2d_research.md`

## `sources/bpf-next/net/bridge/br_if.c`
Purpose: bridge device and port lifecycle management, including port attach/detach, promiscuity/unicast-filter programming, MTU/headroom propagation, and bridge-device creation/deletion.

- `port_cost` derives STP path cost from link speed via ethtool, with legacy name-based fallbacks. `br_port_carrier_check` maps carrier changes into port STP enable/disable transitions.
- Promiscuity management is centralized in `br_port_set_promisc`, `br_port_clear_promisc`, and `br_manage_promisc`. Static FDB sync/unsync (`br_fdb_sync_static`, `br_fdb_unsync_static`) is used when ports can rely on unicast filtering instead of promiscuous receive.
- Port creation/destruction is split between `new_nbp`, `del_nbp`, `destroy_nbp_rcu`, and helpers like `nbp_update_port_count`, `nbp_backup_change`, and `nbp_backup_clear`. `del_nbp` tears down sysfs, STP, MRP/CFM, VLAN state, FDB entries, upper-device links, RX handlers, multicast state, and RCU lifetime.
- `br_add_if` is the main attach path: validates device type/ownership, creates `net_bridge_port`, registers RX handler, links upper device, updates promiscuity/headroom, inserts local FDB entries, initializes VLAN handling, and enables STP as needed. `br_del_if` is the inverse.
- Device-level orchestration includes `br_add_bridge`, `br_del_bridge`, `br_dev_delete`, `br_mtu_auto_adjust`, and `br_features_recompute`.
- Integration role: this file is the glue between bridge core state and the netdevice model; it triggers FDB maintenance in [br_fdb.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_fdb.c), multicast membership setup, MRP/MST teardown, sysfs, and notifications.
- Risks/study notes: attach error unwinding is long and order-sensitive; promiscuity decisions depend on `br->auto_cnt` and VLAN mode; headroom/MTU recomputation affects all ports; backup-port bookkeeping must remain symmetric across add/remove and redirection changes.
