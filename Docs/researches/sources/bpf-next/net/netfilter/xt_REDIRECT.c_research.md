# Research: sources/bpf-next/net/netfilter/xt_REDIRECT.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_REDIRECT.c`
- Purpose: `REDIRECT` NAT target for redirecting traffic to local machine/port.
- Key symbols: `redirect_tg4()`, `redirect_tg6()`, family-specific range validation, conntrack namespace lifecycle.
- Dependencies: `nf_nat_redirect_ipv4/ipv6`, `nf_nat_range2` or IPv4 compat range structure.
- Integration role: `nat` table target restricted to prerouting/local-out, typically for local transparent services.
- Risks/study notes: explicit IP mapping is rejected because redirect chooses local address semantics; IPv4 compat structure is translated into modern range fields.
