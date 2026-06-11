# Research: sources/bpf-next/net/netfilter/nf_conntrack_proto_udp.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_udp.c`
- Purpose: lightweight UDP conntrack with checksum/header validation, unreplied vs replied timeouts, and “stream-like” promotion after bidirectional activity.
- Important symbols/config: `udp_error()`, `nf_conntrack_udp_packet()`, timeout netlink conversion helpers, `nf_conntrack_udp_init_net()`, `nf_conntrack_l4proto_udp`.
- Dependencies/integration: uses per-net UDP timeout arrays and optional flow-table offload timeout state. Netlink tuple handling reuses generic port tuple serializers.
- Risks/study notes: a zero UDP checksum is accepted. “Assured” status is set only after reply traffic stays active beyond `2 * HZ`, so one-shot request/reply traffic does not immediately get long-lived treatment.
