# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_ctl.c

Source group: `group-004105-ee92248d646c`
Grouped report: `Docs/researches/groups/group-004105-ee92248d646c_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_ctl.c`
Purpose: IPVS control plane. It manages services and destinations, service hash tables and resizing, sysctls/procfs, sockopt and Generic Netlink APIs, notifier cleanup, and per-netns control initialization.

Important symbols/configuration:
- Service-table core: `ip_vs_svc_hash()`, `ip_vs_svc_unhash()`, `ip_vs_service_find()`, `svc_resize_work_handler()`.
- Destination management: `ip_vs_add_dest()`, `ip_vs_edit_dest()`, `ip_vs_del_dest()`, `ip_vs_lookup_dest()`, `ip_vs_find_real_service()`, `ip_vs_find_tunnel()`.
- Service lifecycle: `ip_vs_add_service()`, `ip_vs_edit_service()`, `ip_vs_del_service()`, `ip_vs_flush()`.
- Destination trash keeps removed dests alive while connections still reference them: `ip_vs_trash_put_dest()`, `ip_vs_trash_get_dest()`, `ip_vs_dest_trash_expire()`.
- Stats/export helpers: `ip_vs_copy_stats()`, `ip_vs_zero_stats()`, procfs show functions, sockopt getters, Generic Netlink dump/fill routines.
- Sysctl table `vs_vars[]` exposes runtime tuning such as `conn_lfactor`, `svc_lfactor`, `backup_only`, `schedule_icmp`, `nat_icmp_send`, estimator settings, and sync-daemon parameters.

Dependencies and integration:
- Calls back into core for hook registration/unregistration and uses the estimator subsystem for service/dest/total counters.
- Uses scheduler modules and persistence engines by name, and manages their module refs through bind/unbind helpers.
- Integrates with procfs, sysctl, legacy sockopt ABI, Generic Netlink ABI, and netdevice notifier cleanup for cached routes.
- Service table behavior mirrors the resizable-hash design in core; connection-table sizing is also triggered here during first-service creation.

Risks:
- Locking is dense: `service_mutex`, `svc_resize_sem`, RCU, seqcounts, bucket locks, per-dest locks, and trash locks all interact.
- ABI split is real: old sockopt paths are IPv4-centric and cannot expose heterogeneous AF destination pools.
- Mixed-family destinations are allowed only in constrained cases and explicitly block sync-daemon setup.
- Trash/refcount lifecycle is easy to get wrong conceptually; deleted destinations may persist for active connections and later be reattached.

Study notes:
- Read service lookup/resizing together; they explain most control-plane scalability decisions.
- Compare sockopt and Generic Netlink handlers to see how old IPv4-only ABI maps to the newer nested-attribute interface.
- The control-plane cleanup path is staged: flush services first, then trash/sysctl/procfs/estimator teardown.
