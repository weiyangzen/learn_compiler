# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_filter.c

Source group: `group-002623-6baf08a4e173`
Grouped report: `Docs/researches/groups/group-002623-6baf08a4e173_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qede/qede_filter.c`
- Houses filter/control-plane logic above `qed`: aRFS filter lifecycle, ethtool Rx classification rules, tc-flower parsing, RSS parameter preparation, VLAN/MAC/multicast programming, UDP tunnel port sync, and XDP reload plumbing.
- The aRFS subsystem is represented by `struct qede_arfs` and `struct qede_arfs_fltr_node`. Filters are stored in small hash buckets, DMA-map a synthetic packet header, and are programmed asynchronously via `ops->ntuple_filter_config()`. `qede_arfs_filter_op()` is the completion callback that finalizes add/delete transitions and handles queue migration.
- VLAN/MAC filtering is stateful and quota-aware. `qede_vlan_rx_add_vid()` / `qede_vlan_rx_kill_vid()` maintain an internal VLAN list, spend real hardware filter credits when possible, and fall back to `accept_any_vlan` mode when the requested VLAN set exceeds firmware quota. `qede_set_mac_addr()` also interacts with the VF bulletin-update hook when the interface is down.
- RSS integration lives in `qede_fill_rss_params()`, which lazily initializes the indirection table, RSS key, and capability bits, then converts queue indices into backend queue handles used by `vport_update`.
- Rx mode handling combines primary unicast replacement, secondary unicast programming, multicast setup, and promiscuous/allmulti decisions. `qede_config_rx_mode()` is the core worker behind `qede_set_rx_mode()`.
- tc/ethtool flow parsing is substantial. The code converts flower rules or `ethtool_rx_flow_spec` into `qede_arfs_tuple`, validates exact-match-only IPv4/IPv6/L4 fields, enforces a single active filter mode (`5-tuple`, `L4_PORT`, `IP_SRC`, `IP_DEST`), and builds a minimal synthetic Ethernet/IP/TCP/UDP header for firmware matching.
- Dependencies are extensive: Linux netdevice address lists, UDP tunnel NIC API, flow dissector / tc-flower helpers, ethtool flow-rule conversion helpers, DMA mapping, and the lower `qed` filter/tunnel/vport callbacks.
- Risks and study notes: tc-flower action parsing accepts `DROP` and `QUEUE`, but `qede_add_tc_flower_fltr()` unconditionally sets `n->b_is_drop = true` and never applies a queue/VF destination, so visible code only programs drop rules; user-visible rule enumeration (`qede_get_cls_rule_all()` / `qede_get_cls_rule_entry()`) searches bucket 0 only, which matches manually added rules here but not hashed aRFS entries; and filter lifetime is asynchronous, so lock/order issues around `used`, `state`, and DMA unmap are central when debugging.
