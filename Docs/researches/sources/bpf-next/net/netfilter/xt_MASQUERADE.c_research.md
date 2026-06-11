# Research: sources/bpf-next/net/netfilter/xt_MASQUERADE.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_MASQUERADE.c`
- Purpose: `MASQUERADE` NAT target for dynamic-source-address SNAT.
- Key symbols: IPv4 `masquerade_tg()` translating old compat range to `nf_nat_range2`, optional IPv6 `masquerade_tg6()`, notifier registration in module init/exit.
- Dependencies: conntrack namespace refs, `nf_nat_masquerade_ipv4/ipv6`, global masquerade inet notifiers.
- Integration role: postrouting `nat` target that chooses source address from outgoing interface/route state rather than fixed mapping.
- Risks/study notes: checkentry rejects explicit MAP_IPS for both families; module init must successfully register both xt targets and masquerade notifiers.
