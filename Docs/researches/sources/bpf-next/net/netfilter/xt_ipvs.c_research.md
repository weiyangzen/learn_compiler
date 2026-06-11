# Research: sources/bpf-next/net/netfilter/xt_ipvs.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_ipvs.c`
- Purpose: `ipvs` match over IPVS-managed packets and connection properties.
- Key symbols: `ipvs_mt()` can match bare `skb->ipvs_property`, L4 protocol, virtual port, controlling connection port, conntrack direction, forwarding method, and virtual address. It retrieves an `ip_vs_conn` via protocol-specific `conn_out_get`.
- Dependencies/integration: combines xtables, IPVS core (`net_ipvs`, `ip_vs_fill_iph_skb`, `ip_vs_proto_get`), and conntrack for direction checks.
- Risks/study notes: only meaningful on packets already marked as IPVS property; family validation happens in `ipvs_mt_check()`. The `__ip_vs_conn_put(cp)` path is mandatory and is handled correctly.
