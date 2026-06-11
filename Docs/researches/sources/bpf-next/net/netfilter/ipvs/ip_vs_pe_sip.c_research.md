# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_pe_sip.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_pe_sip.c`
Implements the SIP persistence engine `sip`, using SIP `Call-ID` header content as persistence data. Core pieces are `get_callid`, `ip_vs_sip_fill_param` to parse UDP payload and attach `pe_data`, `ip_vs_sip_ct_match` for template matching, `ip_vs_sip_hashkey_raw` for hashing raw persistence bytes, and a UDP-only `conn_out` hook. Dependencies include nf_conntrack SIP header parsing (`ct_sip_get_header`), skb linearization, and the PE registry in `ip_vs_pe.c`; integration is via the `ip_vs_pe` vtable. Risks include payload parsing fragility, header-format assumptions around line terminators, and the fact that failure to parse silently falls back to default persistence logic.
