# Research: sources/bpf-next/net/bridge/br_fdb.c

Source group: `group-004038-e537d431cf2d`
Grouped report: `Docs/researches/groups/group-004038-e537d431cf2d_research.md`

## `sources/bpf-next/net/bridge/br_fdb.c`
Purpose: bridge forwarding database (FDB) lifecycle, lookup, learning, aging, netlink export, and synchronization with switchdev and device unicast filters.

- Core storage is split between `br->fdb_hash_tbl` (`rhashtable`, keyed by `struct net_bridge_fdb_key`) and `br->fdb_list` (`hlist`) for traversal. `br_fdb_init`, `br_fdb_hash_init`, and `fdb_create` set up allocation and insertion.
- Entry state is encoded in `fdb->flags`; important transitions are handled by `has_expired`, `fdb_to_nud`, `fdb_add_entry`, `br_fdb_update`, `br_fdb_external_learn_add`, and `fdb_delete`. Aging depends on `hold_time(br)`, which switches between `forward_delay` and `ageing_time` during topology changes.
- Netlink integration is centered on `fdb_fill_info`, `fdb_notify`, `br_fdb_dump`, `br_fdb_get`, `br_fdb_add`, `br_fdb_delete`, and bulk flush via `br_fdb_delete_bulk`. The file validates `NDA_*` attributes and maps bridge flags to `NUD_*`, `NTF_*`, and `NFEA_*`.
- Local/static entries are tightly coupled to device address programming: `fdb_add_hw_addr`, `fdb_del_hw_addr`, `br_fdb_changeaddr`, `br_fdb_change_mac_address`, `br_fdb_toggle_local_vlan_0`, and per-VLAN helpers keep port unicast filters aligned with bridge-local MAC reachability.
- Integration role: ingress learning from [br_input.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_input.c), egress destination resolution for unicast forwarding, bridge/port add-remove flows from [br_if.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_if.c), and switchdev notifications for hardware offload.
- Risks/study notes: concurrency is subtle (`RCU` plus `hash_lock`, `READ_ONCE`/`WRITE_ONCE`); deletion during traversal relies on RCU-delayed free; `fdb_notify` assumes `fdb_nlmsg_size()` stays exact; `BR_FDB_DYNAMIC_LEARNED` accounting must stay balanced on every state transition.
