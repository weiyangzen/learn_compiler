# Research: sources/bpf-next/net/core/rtnetlink.c

Source group: `group-004051-d8fbec717164`
Grouped report: `Docs/researches/groups/group-004051-d8fbec717164_research.md`

## `sources/bpf-next/net/core/rtnetlink.c`
Purpose: core `NETLINK_ROUTE` dispatcher and serializer for link, bridge/FDB/MDB, and stats operations. It owns RTNL locking, message-handler registration, per-net rtnetlink socket setup, and the common encode/decode paths for `RTM_{NEW,GET,SET,DEL}LINK`, `RTM_*NEIGH`, `RTM_*MDB`, and `RTM_{GET,SET}STATS`.

Important symbols/configuration:
- RTNL lock API: `rtnl_lock()`, `__rtnl_unlock()`, `rtnl_unlock()`, plus per-net variants under `CONFIG_DEBUG_NET_SMALL_RTNL`.
- Handler registry: `struct rtnl_link`, `rtnl_msg_handlers[]`, `rtnl_register_internal()`, `rtnl_unregister_all()`, `__rtnl_register_many()`.
- Link-type registry: `rtnl_link_register()/unregister()`, `rtnl_link_ops_get()`, `rtnl_link_ops_put()`, `link_ops` list with SRCU lifetime control.
- AF-specific extension hooks: `rtnl_af_register()/unregister()`, `rtnl_af_lookup()`, `rtnl_af_ops` list.
- Major request paths: `rtnl_newlink()`, `rtnl_setlink()`, `rtnl_dellink()`, `rtnl_getlink()`, `rtnl_dump_ifinfo()`, `rtnl_stats_get()/dump()/set()`, `rtnl_fdb_*()`, `rtnl_mdb_*()`.
- Message building: `if_nlmsg_size()`, `rtnl_fill_ifinfo()`, `rtnl_fill_statsinfo()`, `rtmsg_ifinfo_build_skb()`.
- Policies: `ifla_policy`, `ifla_info_policy`, `ifla_vf_policy`, `ifla_port_policy`, `ifla_xdp_policy`, stats/MDB policies. These are ABI-critical for netlink validation.

Dependencies/integration:
- Deeply coupled to `struct net_device`, `net_device_ops`, `rtnl_link_ops`, `rtnl_af_ops`, devlink, DPLL, XDP, bridge, SR-IOV VF APIs, per-net namespace APIs, and netlink core.
- Acts as the central integration layer between userspace netlink clients and driver/subsystem callbacks like `ndo_set_vf_*`, `ndo_fdb_*`, `ndo_bridge_*`, `ndo_mdb_*`, `ops->newlink/changelink/dellink`, `af_ops->fill/set_*`.
- Registers per-net rtnetlink sockets in `rtnetlink_net_init()` and initial handler table in `rtnetlink_init()`.

Risks:
- Large partial-commit surface in `do_setlink()`: many setters run sequentially; on later failure it warns that interface state may already be inconsistent.
- Buffer-sizing correctness is critical: `if_nlmsg_size()` and `if_nlmsg_stats_size()` must stay in sync with fill functions; `-EMSGSIZE` is treated as a kernel bug in several paths.
- Locking is subtle: RTNL, per-net RTNL, SRCU, RCU, and `pernet_ops_rwsem` interact; `__rtnl_unlock()` explicitly guards against `net_todo_list` deadlock scenarios.
- ABI stability matters: legacy parsing hacks for old iproute2 are preserved in dump paths, and policy strictness differs between strict/non-strict modes.
- Bulk delete support is explicitly gated by `RTNL_FLAG_BULK_DEL_SUPPORTED`; missing flag returns protocol-level refusal.

Study notes:
- Read in layers: handler registration/dispatch, link object lifecycle, netlink encode/decode, then bridge/FDB/MDB/stats extensions.
- Track where callbacks cross subsystem boundaries: `rtnl_link_ops`, `rtnl_af_ops`, `net_device_ops`.
- The per-attribute policy tables are the fastest way to understand accepted userspace ABI.
