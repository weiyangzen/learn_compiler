# Research: sources/bpf-next/net/ipv4/netfilter/nf_defrag_ipv4.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nf_defrag_ipv4.c`
- Purpose: shared IPv4 defragmentation support module for netfilter/conntrack users.
- Important symbols: `ipv4_conntrack_defrag()` runs on PREROUTING and LOCAL_OUT, skips sockets marked `NODEFRAG`, tracked-loopback cases, and untracked packets where appropriate, then calls `ip_defrag()` for fragmented packets; `nf_defrag_ipv4_enable()` / `nf_defrag_ipv4_disable()` refcount per-net hook registration; `nf_ct_defrag_user()` chooses defrag-user namespace based on hook, bridge prerouting, and conntrack zone.
- Dependencies: IP defrag core, conntrack and conntrack-zone helpers, bridge netfilter detection, per-net subsystem state, RCU-exported `nf_defrag_v4_hook`.
- Integration role: provides an on-demand defrag service that conntrack/NAT/raw-before-defrag consumers can enable per netns.
- Risks: refcount overflow is explicitly checked; user-id selection for fragment queues must remain stable across bridge and conntrack-zone cases to avoid cross-flow confusion.
- Study notes: important for understanding why raw-table priority and conntrack interaction matter for fragmented IPv4 traffic.
