# Research: sources/bpf-next/net/ipv4/igmp.c

Source group: `group-004064-650bb1264e15`
Grouped report: `Docs/researches/groups/group-004064-650bb1264e15_research.md`

## `sources/bpf-next/net/ipv4/igmp.c`
- Purpose: IPv4 multicast membership and IGMP protocol implementation, including IGMPv1/v2/v3 queries/reports, socket/interface membership bookkeeping, source filtering, timers, procfs views, and device lifecycle hooks.
- Important symbols: `IGMP_V1_SEEN()` / `IGMP_V2_SEEN()` capture querier compatibility mode; timer/report machinery includes `igmp_start_timer()`, `igmp_send_report()`, `igmpv3_send_report()`, `igmp_heard_query()`, and `igmp_heard_report()`; membership APIs include `ip_mc_join_group()`, `ip_mc_leave_group()`, `ip_mc_source()`, `ip_mc_msfilter()`, `ip_mc_sf_allow()`; validation helpers `ip_mc_check_igmp*()` parse/verify IGMP packets.
- Dependencies/config: much of the behavior is gated by `CONFIG_IP_MULTICAST`; state lives across `struct in_device`, `struct ip_mc_list`, and `struct ip_sf_list`; concurrency mixes RTNL, RCU, per-group spinlocks, timers, netdevice notifications, and procfs iterators.
- Integration role: owns interface multicast filter programming, socket multicast membership state, outbound IGMP reports/leaves, and acceptance/filtering of multicast data based on per-socket/per-interface source filters.
- Risks/study notes: the most complex logic is IGMPv3 source-filter state transition handling (`sources`, `tomb`, `crcount`, include/exclude mode changes); there are parallel data structures for socket memberships and interface memberships; many code paths special-case `224.0.0.x` local multicast and querier version downgrade behavior; timer refcounting and deletion records are easy places to study for lifetime bugs.
