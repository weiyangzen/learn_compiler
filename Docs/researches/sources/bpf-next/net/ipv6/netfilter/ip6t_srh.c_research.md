# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_srh.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_srh.c`
Purpose: xtables match for Segment Routing Header (SRH), with revision 0 basic field matching and revision 1 SID-aware matching.

Important symbols/configuration: `srh_mt6` and `srh1_mt6` locate a routing header, require `type == IPV6_SRCRT_TYPE_4`, validate `segments_left <= first_segment`, then match next-header, hdrlen, segments-left, last-entry, tag, and in rev1 optionally previous/next/last SID addresses with masks; helper macro `NF_SRH_INVF` centralizes inversion logic. Two match registrations expose revisions 0 and 1.

Dependencies: SRv6 header definitions (`net/seg6.h`), IPv6 routing-header parsing, xtables SRH ABI.

Integration role: gives ip6tables policy visibility into SRv6 traffic structure and active SID progression.

Risks: field interpretation tracks SRH draft/renaming history (`first_segment` vs `last_entry`); SID offset calculations depend on SRH layout and current `segments_left`; no `hotdrop` on parse failures, mostly false-negative behavior.

Study notes: revision 1 is the more operationally useful variant because it understands PSID/NSID/LSID matching.
