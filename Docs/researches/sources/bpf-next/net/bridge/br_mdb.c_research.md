# Research: sources/bpf-next/net/bridge/br_mdb.c

Source group: `group-004038-e537d431cf2d`
Grouped report: `Docs/researches/groups/group-004038-e537d431cf2d_research.md`

## `sources/bpf-next/net/bridge/br_mdb.c`
Purpose: multicast database (MDB) control plane for bridge multicast snooping, including netlink dump/get/add/delete/flush, router-port export, and source-specific multicast state.

- Dump/export path: `br_rports_size`, `br_rports_fill_info`, `br_mdb_fill_info`, `br_mdb_dump`, `br_mdb_get_reply_alloc`, and `br_mdb_get_reply_fill` serialize MDB entries, per-port groups, source lists, timers, and router-port state into nested `MDBA_*` netlink attributes.
- Notification path: `br_mdb_notify`, `br_mdb_flag_change_notify`, and `br_rtr_notify` emit RTNL multicast updates and optionally switchdev notifications.
- Configuration parsing is layered: `br_mdb_config_init`, `br_mdb_config_attrs_init`, `br_mdb_config_src_list_init`, and `br_mdb_get_parse` validate nested `MDBE_ATTR_*` attributes, source address shape, filter mode, protocol, and VLAN context selection through `__br_mdb_choose_context`.
- Group mutation logic distinguishes host joins, `(*,G)`, and `(S,G)` paths. Key helpers are `br_mdb_add_group`, `br_mdb_add_group_star_g`, `br_mdb_add_group_sg`, `br_mdb_add_group_srcs`, replacement variants, `__br_mdb_add`, `__br_mdb_del`, `br_mdb_flush`, and `br_mdb_del_bulk`.
- Integration role: this is the userspace-facing multicast membership layer used by bridge snooping and by forwarding decisions in [br_forward.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_forward.c) and ingress classification in [br_input.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_input.c).
- Risks/study notes: state is split across bridge-wide MDB entries, per-port groups, per-source entries, and VLAN-scoped multicast contexts; lock coverage is important (`multicast_lock`, RCU during dump/fill); source-specific replication rules for `(*,G)` EXCLUDE vs `(S,G)` are non-trivial and worth tracing separately.
