# Research: sources/bpf-next/net/ipv4/route.c

Source group: `group-004069-3b67584f6a81`
Grouped report: `Docs/researches/groups/group-004069-3b67584f6a81_research.md`

## `sources/bpf-next/net/ipv4/route.c`

Purpose: core IPv4 routing implementation for input/output route resolution, route/dst allocation, PMTU and ICMP redirect handling, per-netns route sysctls, `/proc` stats, and rtnetlink route lookup replies. It is the glue between FIB lookups, `dst_entry` lifecycle, neighbour resolution, lwtunnel/xfrm hooks, and packet forwarding/local-delivery decisions.

Important symbols/configuration: `ipv4_dst_ops` defines the IPv4 `dst_ops` vtable; `ip_tos2prio` maps TOS/ECN to qdisc priorities; `rt_cache_stat` and `/proc/net/rt_cache` / `/proc/net/stat/rt_cache` expose legacy stats; PMTU/redirect tunables include `ip_rt_gc_timeout`, `ip_rt_redirect_*`, `ip_rt_error_*`; FNHE state is managed by `find_exception()`, `update_or_create_fnhe()`, `rt_bind_exception()`. Key routing paths are `ip_route_input_rcu()`, `ip_route_input_slow()`, `__mkroute_input()`, `ip_route_output_key_hash_rcu()`, and `__mkroute_output()`. Multipath behavior is heavily `CONFIG_IP_ROUTE_MULTIPATH`-gated via `fib_multipath_hash()` and related helpers. Netlink GETROUTE is handled by `inet_rtm_getroute()`/`rt_fill_info()`. Per-netns route sysctls are registered under `net/ipv4/route`.

Dependencies/integration: depends on FIB/rules (`fib_lookup`, `fib_select_path`, `fib_validate_source`), neighbour/ARP and IPv6 gateway helpers, lwtunnel and XFRM, inetpeer rate limiting for ICMP, procfs/seq_file, netns/pernet registration, and rtnetlink. This file is central to how IPv4 packets transition from lookup results into cached `rtable` objects consumed by TCP, forwarding, ICMP, multicast routing, and netlink diagnostics.

Risks: concurrency is nontrivial throughout: RCU-protected cached routes, per-CPU output caches, FNHE updates under `fnhe_lock`, and manual dst reference transfers (`dst_hold`, `dst_release`, `dst_dev_put`). PMTU/redirect correctness depends on careful route invalidation via `dst.obsolete` and generation IDs. Behavior varies substantially with config flags (`CONFIG_PROC_FS`, `CONFIG_SYSCTL`, `CONFIG_IP_ROUTE_MULTIPATH`, `CONFIG_IP_MROUTE`, `CONFIG_XFRM`, `CONFIG_IP_ROUTE_CLASSID`), so call paths differ across builds. There is also policy-sensitive handling around martians, loopback/localnet exceptions, multicast/broadcast shortcuts, and bridge ports.

Study notes: read in this order for comprehension: `ipv4_dst_ops` and `rt_dst_alloc()` for object model, `ip_route_input_rcu()`/`ip_route_input_slow()` for ingress, `ip_route_output_key_hash_rcu()`/`__mkroute_output()` for egress, then FNHE/PMTU helpers, then rtnetlink/sysctl registration. The file still exposes “cache” terminology, but visible logic is mostly per-nexthop/per-exception `dst` caching rather than the historical global route cache.
