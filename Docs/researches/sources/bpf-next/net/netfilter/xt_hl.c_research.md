# Research: sources/bpf-next/net/netfilter/xt_hl.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_hl.c`
- Purpose: two small matches: IPv4 `ttl` and IPv6 `hl` (hop limit) comparisons.
- Key symbols: `ttl_mt()` and `hl_mt6()` implement EQ/NE/LT/GT modes; `ttl_mt_check()` and `hl_mt6_check()` validate enum-like mode ranges.
- Dependencies/integration: separate registrations for IPv4 `ttl` and IPv6 `hl`.
- Risks/study notes: behavior is straightforward; invalid mode falls through to `false` even after check-time validation.
