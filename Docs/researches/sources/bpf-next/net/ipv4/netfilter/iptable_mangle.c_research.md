# Research: sources/bpf-next/net/ipv4/netfilter/iptable_mangle.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/iptable_mangle.c`
- Purpose: concrete IPv4 `mangle` table module plus LOCAL_OUT reroute handling.
- Important symbols: `ipt_mangle_out()` snapshots source/dest/mark/TOS, runs `ipt_do_table()`, and calls `ip_route_me_harder()` if any routing-relevant field changed; `iptable_mangle_hook()` uses that path only for `NF_INET_LOCAL_OUT`.
- Dependencies: `ip_tables.c`, `ip_route_me_harder()` from `netfilter.c`, xtables template/hook-op helpers.
- Integration role: provides the legacy mangle table and ensures modified locally generated packets get rerouted correctly.
- Risks: reroute trigger is broad but deliberate; any target that mutates these fields can change egress, XFRM, or policy routing outcome after the table returns.
- Study notes: the extra LOCAL_OUT logic is the main reason this file exists separately from the generic table wrapper pattern.
