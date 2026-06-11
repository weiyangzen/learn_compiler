# Research: sources/bpf-next/include/linux/igmp.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/igmp.h`
- Purpose: kernel IGMP and IPv4 multicast membership support header.
- Important symbols: transport-header accessors (`igmp_hdr()`, `igmpv3_report_hdr()`, `igmpv3_query_hdr()`), membership/source-filter structures (`ip_sf_socklist`, `ip_mc_socklist`, `ip_sf_list`, `ip_mc_list`), IGMPv3 exponential decoding macros, `ip_mc_may_pull()`, and many multicast membership management function declarations.
- Dependencies/integration: depends on skb/IP/timer/refcount/socket option types; this is a core interface between IPv4 multicast code and sockets/devices.
- Risks: source-filter lists combine RCU, timers, refcounts, and per-interface state; misuse is likely to cause lifetime bugs. `ip_mc_may_pull()` must verify both transport offset and skb linearization.
- Study notes: focus on the data structures if researching multicast state machines; the macros encode IGMPv3 field interpretation directly from the spec.
