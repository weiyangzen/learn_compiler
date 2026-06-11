# Research: sources/bpf-next/net/netfilter/nf_conntrack_proto_icmp.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_icmp.c`
- Purpose: ICMPv4 tuple extraction, inversion, timeout refresh, and ICMP error-to-related-connection resolution.
- Important symbols/config: `icmp_pkt_to_tuple()`, `nf_conntrack_invert_icmp_tuple()`, `nf_conntrack_icmp_packet()`, `nf_conntrack_inet_error()`, `nf_conntrack_icmpv4_error()`, plus netlink/timeout adapters.
- Dependencies/integration: uses inner-packet tuple parsing (`nf_ct_get_tuplepr()`), tuple inversion, conntrack lookup, per-net timeout state, and invalid-packet logging. Registered as `nf_conntrack_l4proto_icmp`.
- Risks/study notes: only a small set of request types can create new ICMP conntracks. `nf_conntrack_inet_error()` explicitly validates outer destination against the found conntrack tuple to avoid bogus `RELATED` classification. Invalid/error paths typically return `-NF_ACCEPT`, letting callers distinguish “malformed” from accepted traffic.
