# Research: sources/bpf-next/net/ipv6/af_inet6.c

Source group: `group-004076-3da8ef910194`
Grouped report: `Docs/researches/groups/group-004076-3da8ef910194_research.md`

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
