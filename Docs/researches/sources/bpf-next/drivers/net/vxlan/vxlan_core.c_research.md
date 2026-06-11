# Research: sources/bpf-next/drivers/net/vxlan/vxlan_core.c

Source group: `group-002716-7fd7e82cfeb8`
Grouped report: `Docs/researches/groups/group-002716-7fd7e82cfeb8_research.md`

## `sources/bpf-next/drivers/net/vxlan/vxlan_core.c`
- **Purpose:** Main VXLAN driver implementation: device creation/configuration, socket sharing, RX/TX encapsulation paths, FDB lifecycle, netlink/ethtool hooks, per-net registration, and switchdev/nexthop integration.
- **Important symbols/config:** `vxlan_fdb_*` manages forwarding entries and remotes; `vxlan_rcv()` decapsulates and dispatches ingress traffic; `vxlan_xmit()` / `vxlan_xmit_one()` encapsulate egress; `vxlan_sock_add()` / `vxlan_sock_release()` manage shared UDP sockets; `vxlan_nl2conf()`, `vxlan_config_validate()`, and `vxlan_link_ops` implement rtnetlink configuration. Module params `udp_port` default to `8472` and `log_ecn_error` toggles ECN error logging.
- **Dependencies:** Uses core kernel networking APIs (`udp_tunnel_*`, GRO, nexthop, switchdev, rtnetlink, neighbour tables, multicast join/leave) plus local helpers from `vxlan_private.h`, `vxlan_mdb.c`, `vxlan_multicast.c`, and `vxlan_vnifilter.c`.
- **Integration role:** This is the coordinating file. It exposes the netdevice operations, rtnl link type `"vxlan"`, per-net namespace setup/teardown, switchdev notifier behavior, and exported helpers like `vxlan_dev_create()`, `vxlan_fdb_find_uc()`, `vxlan_fdb_replay()`, and `vxlan_fdb_clear_offload()`.
- **Risks:** Heavy concurrency: FDB and socket state mix RCU, `hash_lock`, BH-disabled spinlocks, refcounts, timers, and RTNL. Error rollback is nontrivial in FDB update/create/replace flows. Metadata mode, GPE, GBP, VNIFILTER, and nexthop-backed FDBs have special cases that can subtly diverge. Reserved-bit validation intentionally rejects packets that RFC7348 would ignore, so config mismatches can become drop paths.
- **Study notes:** Read in this order: device config (`vxlan_validate`/`vxlan_nl2conf`/`vxlan_config_validate`), socket attach/open, FDB update/delete/flush, RX pipeline (`vxlan_rcv`), then TX pipeline (`vxlan_xmit`). The default all-zero MAC entry is the fallback tunnel destination and is central to both standard and VNIFILTER flows.
