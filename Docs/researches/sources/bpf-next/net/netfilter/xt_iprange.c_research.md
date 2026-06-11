# Research: sources/bpf-next/net/netfilter/xt_iprange.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_iprange.c`
- Purpose: `iprange` match for arbitrary source/destination IPv4 or IPv6 ranges.
- Key symbols: `iprange_mt4()` uses host-order comparisons on `saddr/daddr`; `iprange_ipv6_lt()` provides lexicographic IPv6 ordering; `iprange_mt6()` applies the same min/max logic to IPv6.
- Dependencies/integration: `xt_iprange_mtinfo` supplies min/max unions and flag bits.
- Risks/study notes: there is no explicit `checkentry`; correctness assumes userspace provides coherent min/max ranges and flags. Debug logs are the only visibility on mismatches.
