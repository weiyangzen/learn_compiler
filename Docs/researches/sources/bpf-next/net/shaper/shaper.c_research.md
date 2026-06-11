# Research: sources/bpf-next/net/shaper/shaper.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/shaper/shaper.c`
Purpose: core net shaper generic-netlink subsystem. It manages per-netdevice shaper hierarchies, parsing/validation of shaper requests, transactional insert/group/delete flows, capability reporting, and cleanup on netdevice changes.

Important symbols/configuration: hierarchy state `struct net_shaper_hierarchy { struct xarray shapers; }`, context `struct net_shaper_nl_ctx`, handle/index converters, parsing helpers (`net_shaper_parse_handle/info/node/leaf`), transaction helpers (`net_shaper_pre_insert`, `net_shaper_commit`, `net_shaper_rollback`), operations (`net_shaper_nl_get/set/delete/group/cap_get_*`), and cleanup hooks (`net_shaper_flush_netdev`, `net_shaper_set_real_num_tx_queues`). Netlink family registration happens in `shaper_init()` via `subsys_initcall`.

Dependencies: generic netlink, `uapi/linux/net_shaper.h`, per-driver `net_shaper_ops` exposed via `netdev_ops`, `xarray`, netdevice ref/lock helpers, and generated helpers from `shaper_nl_gen.h`.

Integration role: generic framework that stores software-visible shaper topology and delegates hardware/application-specific behavior to device-provided `net_shaper_ops`. It also enforces handle semantics for scopes `NETDEV`, `NODE`, and `QUEUE`.

Risks: transactional behavior is subtle. `net_shaper_pre_insert()` creates tentative xarray entries marked `NET_SHAPER_NOT_VALID`; device op failures must call rollback or stale placeholders remain. Grouping can implicitly allocate `NODE` ids, relink parents, and delete orphan nodes later, so leaf counts (`shaper->leaves`) are correctness-critical. Some delete paths pass `extack == NULL`, so driver delete callbacks must tolerate that. RCU lookup plus xarray mutation means lifetime rules are important.

Study notes: understand handle encoding first: upper bits are scope, lower bits are id. Then read `__net_shaper_group()` and `__net_shaper_delete()`; they define most of the hierarchy semantics beyond simple CRUD.
