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

## `sources/bpf-next/net/ipv6/addrconf_core.c`
Purpose: small core/support layer used even when “full” IPv6 address configuration code is modular or partially unavailable. It provides address classification, notifier chains, exported well-known IPv6 constants, and final `inet6_dev` destruction.

Important symbols/configuration:
- `__ipv6_addr_type()` is the central visible address classifier. It distinguishes global unicast, multicast with scope, link/site local, ULA (`fc00::/7`), loopback, v4-compatible, v4-mapped, and unspecified.
- `inet6addr_chain` and `inet6addr_validator_chain` provide atomic and blocking notifier chains for address add/remove and validation hooks.
- Exported constants include `in6addr_loopback`, `in6addr_any`, link/interface/site-local all-nodes/all-routers groups.
- `in6_dev_finish_destroy()` is the last-stage `inet6_dev` destructor; actual free happens through RCU callback `in6_dev_finish_destroy_rcu()` after stat teardown.

Dependencies:
- Consumed by `addrconf.c` and other IPv6 subsystems through exported symbols.
- Depends on netdevice ref tracking (`netdev_put`), RCU, percpu SNMP allocations, and shared IPv6 header/type macros.

Integration role:
- It is the shared ABI-ish support surface for IPv6 address consumers: classifiers, notifier registration, and canonical constant addresses.
- It isolates destruction of `inet6_dev` objects from the large state machine in `addrconf.c`.

Risks:
- `__ipv6_addr_type()` semantics are foundational; mistakes ripple into bind checks, source selection, label matching, and routing scope handling.
- `in6_dev_finish_destroy()` warns and bails if the device is not marked dead; callers must complete teardown ordering correctly before dropping the last ref.

Study notes:
- Compare `__ipv6_addr_type()` with its call sites in `addrconf.c`, `addrlabel.c`, and `af_inet6.c`; many higher-level policy checks reduce to this classifier.
- The validator chain is blocking, which explains why `ipv6_add_addr()` distinguishes `can_block`.

## `sources/bpf-next/net/ipv6/addrlabel.c`
Purpose: IPv6 address label policy table implementing RFC6724-style source-address selection labels, with per-net namespace storage and rtnetlink management.

Important symbols/configuration:
- `struct ip6addrlbl_entry` stores prefix, prefix length, optional `ifindex`, reduced `addrtype` discriminator, label, and RCU linkage.
- `ip6addrlbl_init_table` seeds the default policy set: catch-all `::/0`, ULA, site-local, 6to4, 6bone, Teredo, ORCHID, v4-mapped, v4-compatible, loopback.
- `ipv6_addr_label()` is the lookup API used by source-address selection; it returns `IPV6_ADDR_LABEL_DEFAULT` if no policy matches.
- Mutators are `ip6addrlbl_add()` / `ip6addrlbl_del()` with internal ordered insertion via `__ip6addrlbl_add()`.
- Rtnetlink handlers are `ip6addrlbl_newdel()`, `ip6addrlbl_dump()`, `ip6addrlbl_get()`, registered by `ipv6_addr_label_rtnl_register()`.

Dependencies:
- Uses `ipv6_addr_type()` / `ipv6_prefix_equal()` from core IPv6 helpers.
- Consumed directly by `addrconf.c` source-address selection rule `IPV6_SADDR_RULE_LABEL`.
- Relies on per-net namespace registration (`ipv6_addr_label_ops`) and RTNL/netlink attribute parsing.

Integration role:
- This is policy data, not data plane. It feeds label comparisons during source-address selection and exposes admin control through rtnetlink.
- Ordering matters: entries are kept longest-prefix-first, with interface-specific entries preferred over generic ones at equal prefix length.

Risks:
- Matching truncates `type` to mapped/compat/loopback bits; other address classes rely only on prefix and ifindex.
- Replacement/deletion equality uses normalized prefixes plus `prefixlen` and `ifindex`; callers must expect prefix masking.
- No complex validation beyond family/prefix length/default-label prohibition, so user policy can materially alter address selection outcomes.

Study notes:
- The table is effectively a prioritized policy trie implemented as an ordered hlist.
- Follow `ipv6_addr_label()` into `addrconf.c:ipv6_get_saddr_eval()` to see the exact behavioral impact.

## `sources/bpf-next/net/ipv6/af_inet6.c`
Purpose: top-level IPv6 socket-family bring-up and PF_INET6 socket operations. It registers the family, protocol-switch table, per-net sysctls/MIBs, `/proc` hooks, packet receive hook, and user-facing bind/ioctl/send/recv behavior.

Important symbols/configuration:
- `inetsw6[]` is the socket-type to `inet_protosw` dispatch table; `inet6_register_protosw()` / `inet6_unregister_protosw()` manage it.
- `inet6_create()` resolves protocol handlers, optionally autoloads modules, allocates the socket, initializes `ipv6_pinfo`, and runs cgroup/BPF hooks.
- `__inet6_bind()` is the main IPv6 bind validator. It handles scope-id rules, v4-mapped bind behavior, `ipv6_only_sock`, privileged ports, nonlocal bind checks, and BPF post-bind hooks.
- `inet6_ioctl()` routes IPv6-specific ioctls to address config and routing helpers (`addrconf_add_ifaddr`, `addrconf_del_ifaddr`, `addrconf_set_dstaddr`, `ipv6_route_ioctl`).
- `inet6_sendmsg()` / `inet6_recvmsg()` dispatch through current protocol ops; `inet6_sk_rebuild_header()` rebuilds cached IPv6 route state.
- Initialization is `inet6_init()`: protocol registration, family registration, per-net setup, ICMPv6/NDISC/IGMP6/route/flowlabel/anycast/addrconf/exthdr/frag/transport setup, then sysctl.

Dependencies:
- Tightly coupled to transport protocols (`tcpv6`, `udpv6`, `rawv6`, `pingv6`), routing, neighbor discovery, addrconf, multicast routing, anycast, flowlabels, extension headers, BPF cgroup hooks, and per-net MIB/proc infrastructure.
- Uses `ipv6_chk_addr()` from `addrconf.c` during bind validation.

Integration role:
- This file is the entry point that makes “IPv6 networking” available to userspace sockets and glues protocol-family registration to the rest of the IPv6 stack initialization order.
- It also carries module parameters `disable_ipv6` and `autoconf`, which later influence addrconf netns defaults.

Risks:
- `inet6_create()` relies on ordered `inetsw6` lookup and optional module autoloading; incorrect registration flags can shadow or fail protocol resolution.
- `__inet6_bind()` mixes IPv6, v4-mapped, scope-bound, and nonlocal-bind policy. Small changes here affect userspace-visible bind semantics.
- The init unwind path is long and manually staged; any new subsystem must be added with matching teardown ordering.
- `IPV6_ADDRFORM` comment appears multiple times because `sk->sk_prot` can change concurrently with ioctl/send/recv/bind dispatch; callers must always re-read it.

Study notes:
- Read `inet6_init()` as the subsystem dependency map for IPv6.
- For socket semantics, the key path is `inet6_create() -> inet6_bind()/inet6_getname()/inet6_ioctl()/inet6_sendmsg()/inet6_recvmsg()`.

