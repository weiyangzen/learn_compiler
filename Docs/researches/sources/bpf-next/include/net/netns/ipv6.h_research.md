# Research: sources/bpf-next/include/net/netns/ipv6.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/ipv6.h`
The IPv6 counterpart to `netns/ipv4.h`, combining `dst_ops`, sysctl storage, fib6/routing structures, peers, fragmentation state, multicast, notifier ops, and optional segment-routing/IOAM state. The main risk is complexity of ownership and synchronization across RCU, spinlocks, rwlocks, timers, and work items, plus a struct layout that intentionally begins with `ip6_dst_ops`.
