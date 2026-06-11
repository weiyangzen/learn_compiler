# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_proto_udp.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_proto_udp.c`
Provides UDP equivalents of TCP protocol hooks: service lookup and scheduling on first packet, SNAT/DNAT with checksum repair, app binding, and a trivial one-state timeout model. Key symbols are `udp_conn_schedule`, `udp_fast_csum_update`, `udp_snat_handler`/`udp_dnat_handler`, `udp_csum_check`, and the per-netns app tables/timeouts in `__udp_init`. Dependencies are IPVS conn/app core, skb checksum helpers, and optional IPv6 handling. Risks are simpler than TCP but still include partial checksum/offload cases and the semantic weakness of a single “normal” UDP state for long-lived or multi-phase application traffic.
