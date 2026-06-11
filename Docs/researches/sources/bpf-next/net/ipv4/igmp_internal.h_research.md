# Research: sources/bpf-next/net/ipv4/igmp_internal.h

Source group: `group-004064-650bb1264e15`
Grouped report: `Docs/researches/groups/group-004064-650bb1264e15_research.md`

## `sources/bpf-next/net/ipv4/igmp_internal.h`
- Purpose: tiny internal header for IGMP netlink notification support.
- Important symbols: `struct inet_fill_args` carries rtnetlink emission parameters; `inet_fill_ifmcaddr()` is declared for use by the implementation.
- Dependencies/config: depends on core skb/netdevice/ip_mc_list definitions supplied by includers.
- Integration role: shared declaration boundary for multicast-address rtnetlink message construction in `igmp.c`.
- Risks/study notes: small but ABI-adjacent inside the kernel because `inet_fill_ifmcaddr()` shapes multicast address notifications emitted to userspace.
