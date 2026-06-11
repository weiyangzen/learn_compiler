# Research: sources/bpf-next/net/netfilter/nft_tproxy.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/nft_tproxy.c`
- Purpose: nftables `tproxy` expression that assigns transparent proxy sockets to TCP/UDP packets in prerouting.
- Key symbols: `struct nft_tproxy { sreg_addr, sreg_port, family; }`, `nft_tproxy_eval_v4/v6()`, `nft_tproxy_init()` with register parsing.
- Dependencies: `nf_tproxy_*` socket lookups/assignment, `nf_defrag_ipv4/ipv6_enable/disable`, nft register load helpers, IPv6 support gated by `CONFIG_NF_TABLES_IPV6`.
- Integration role: expression only validates on `NF_INET_PRE_ROUTING`; supports family-specific or `NFPROTO_UNSPEC` redirection semantics.
- Risks/study notes: init enables defrag per chosen family but parse errors after enable do not show explicit unwind here; requires correct register widths for address/port and rejects ambiguous `UNSPEC + addr` configuration.
