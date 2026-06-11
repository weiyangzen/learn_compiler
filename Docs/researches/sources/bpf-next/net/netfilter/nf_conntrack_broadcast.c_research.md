# Research: sources/bpf-next/net/netfilter/nf_conntrack_broadcast.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_broadcast.c`
- Purpose: helper for locally generated IPv4 broadcast traffic; installs a permanent expectation so replies from the broadcast domain can match the originating conntrack.
- Important symbols/configuration: single exported routine `nf_conntrack_broadcast_help()` checks local socket origin, broadcast route flag, original direction, discovers interface broadcast mask, clones reply tuple into an expectation, marks it `NF_CT_EXPECT_PERMANENT`, and refreshes master timeout.
- Dependencies/integration/risk/study notes: depends on route metadata, IPv4 interface address iteration, conntrack helper/expect infrastructure, and optional zone copying. Risks are IPv4-only scope, dependence on route/device state, and intentionally broad matching via subnet mask. Study note: this is a small policy helper, not generic conntrack core logic.
