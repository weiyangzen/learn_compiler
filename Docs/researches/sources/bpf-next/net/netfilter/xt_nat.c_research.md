# Research: sources/bpf-next/net/netfilter/xt_nat.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_nat.c`
- Purpose: legacy xtables `SNAT`/`DNAT` targets for revisions 0, 1, and 2, adapting old range structs into `nf_nat_setup_info()`.
- Key symbols: `xt_nat_convert_range()` maps old `nf_nat_ipv4_range` into `nf_nat_range2`; target handlers `xt_snat_target_v{0,1,2}` / `xt_dnat_target_v{0,1,2}` differ only by input ABI and manipulation direction.
- Dependencies/integration: requires conntrack via `nf_ct_netns_get/put()` and NAT core `nf_nat_setup_info()`. Hook/table constraints are encoded in `xt_nat_target_reg[]`.
- Risks/study notes: revision 0 explicitly rejects `rangesize != 1`; runtime asserts expected conntrack state via `WARN_ON`, so incorrect core integration would be visible but not gracefully handled.
