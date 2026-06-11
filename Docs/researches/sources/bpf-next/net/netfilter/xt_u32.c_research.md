# Research: sources/bpf-next/net/netfilter/xt_u32.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_u32.c`
- Purpose: `u32` match for a mini expression language over packet bytes.
- Key symbols: `u32_match_it()` executes each `xt_u32_test`: read a 32-bit word, apply chained `AND`, shifts, and `AT` indirections, then test against one or more min/max ranges. `u32_mt()` XORs result with `invert`.
- Dependencies/integration: works on raw skb bytes using `skb_copy_bits()`; checkentry only validates test-count bounds.
- Risks/study notes: packet offsets and arithmetic overflow checks are crucial, especially around `AT` indirection. This is expressive but easy to misuse because there is little semantic validation beyond array bounds.
