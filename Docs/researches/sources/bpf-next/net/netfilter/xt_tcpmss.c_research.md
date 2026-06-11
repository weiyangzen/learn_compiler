# Research: sources/bpf-next/net/netfilter/xt_tcpmss.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_tcpmss.c`
- Purpose: `tcpmss` match for TCP Maximum Segment Size option ranges.
- Key symbols: `tcpmss_mt()` parses TCP options manually, searching for `TCPOPT_MSS` and validating `TCPOLEN_MSS`.
- Dependencies/integration: protocol-locked to TCP for IPv4/IPv6.
- Risks/study notes: absence of an MSS option returns `info->invert`; malformed or truncated TCP/options hotdrop. Useful to compare with generic TCP option walker patterns in `xt_tcpudp.c`.
