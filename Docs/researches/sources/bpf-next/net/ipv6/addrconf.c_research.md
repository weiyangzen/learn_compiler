# Research: sources/bpf-next/net/ipv6/addrconf.c

Source group: `group-004076-3da8ef910194`
Grouped report: `Docs/researches/groups/group-004076-3da8ef910194_research.md`

## `sources/bpf-next/net/ipv6/addrconf.c`
Purpose: main IPv6 address autoconfiguration engine. It owns per-device IPv6 state creation/destruction, SLAAC prefix handling, DAD, temporary/stable address generation, router solicitation timing, sysctl-backed device policy, `/proc/net/if_inet6`, and rtnetlink/netconf address management APIs.

Important symbols/configuration:
- `ipv6_devconf` and `ipv6_devconf_dflt` are the compiled default knobs for per-interface IPv6 behavior: RA acceptance, DAD, temp addresses, stable secret usage, addr generation mode, forwarding, policy disable, IOAM/SEG6 flags, keep-on-down, etc.
- `struct inet6_dev` lifecycle is centered on `ipv6_add_dev()`, `ipv6_find_idev()`, `addrconf_add_dev()`, `addrconf_ifdown()`, and `in6_dev_finish_destroy()`.
- Address objects are `struct inet6_ifaddr`; core mutators are `ipv6_add_addr()`, `ipv6_del_addr()`, `inet6_addr_add()`, `inet6_addr_modify()`, `inet6_addr_del()`.
- DAD state machine uses `addrconf_dad_start()`, `addrconf_dad_begin()`, `addrconf_dad_work()`, `addrconf_dad_failure()`, `addrconf_dad_completed()`, with `dad_work` on `addrconf_wq`.
- Source-address selection is implemented in `ipv6_dev_get_saddr()` plus rule-scoring helpers like `ipv6_get_saddr_eval()` and `__ipv6_dev_get_saddr()`.
- Prefix/route handling is in `addrconf_prefix_rcv()`, `addrconf_prefix_rcv_add_addr()`, `addrconf_prefix_route()`, `addrconf_get_prefix_route()`, `cleanup_prefix_route()`.
- Stable/random IID generation is in `ipv6_generate_stable_address()`, `ipv6_gen_rnd_iid()`, `ipv6_generate_eui64()`, `addrconf_addr_gen()`.

Dependencies:
- Heavy integration with routing/FIB (`fib6_*`, `ip6_route_add`, `ip6_del_rt`, `rt6_*`), neighbor discovery (`ndisc_send_rs/ns/na`, solicited-node multicast), multicast/anycast helpers, netdevice notifications, netlink/rtnetlink, SNMPv6 stats, sysctl, per-net namespace state, and IPv6 address-label policy (`ipv6_addr_label()`).
- Uses validator/notifier chains from `addrconf_core.c` via `inet6addr_validator_notifier_call_chain()` and `inet6addr_notifier_call_chain()`.

Integration role:
- This is the operational bridge between device events (`NETDEV_*`), RA/SLAAC inputs, user configuration (`ioctl`, rtnetlink, sysctl), and the actual installed IPv6 addresses/routes visible to the rest of the stack.
- It publishes state outward through RTNL groups (`RTNLGRP_IPV6_IFADDR`, `..._IFINFO`, `..._NETCONF`, `..._PREFIX`) and `/proc/net/if_inet6`.

Risks:
- Concurrency is dense: RCU, RTNL, per-device rwlocks, per-address spinlocks, timer/workqueue refcounting. The hold/put symmetry around `rs_timer`, `dad_work`, and list/hash membership is easy to break.
- Prefix-route cleanup logic is subtle; address deletion/modification can leak or prematurely remove prefix routes if flag/lifetime rules are changed incorrectly.
- Stable privacy generation intentionally reads SHA-1 internal state without finalization; callers must preserve the fixed-block assumption.
- `addrconf_ifdown()` mixes “keep permanent addresses on down” with hash removal and route teardown; regressions here affect link flap recovery and VRF/L3-master transitions.
- Source address selection follows multiple RFC-style rules plus Linux-specific policies (`use_oif_addrs_only`, optimistic DAD, labels); small changes can alter routing behavior globally.

Study notes:
- Read in this order: device creation/destruction, address add/delete paths, DAD state machine, prefix receive path, source-address selection, then sysctl/rtnetlink plumbing.
- Track three stores for an address: global hash `inet6_addr_lst`, per-device `addr_list`, and optional temp-address linkage `tempaddr_list`.
- The most important state transitions are `PREDAD -> DAD -> POSTDAD/ERRDAD -> DEAD`.
