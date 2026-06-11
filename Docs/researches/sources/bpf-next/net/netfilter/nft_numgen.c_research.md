# Research: sources/bpf-next/net/netfilter/nft_numgen.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_numgen.c`
Purpose: generate numbers either incrementally modulo N or pseudo-randomly modulo N, storing the result in a register. Important symbols are `nft_ng_inc_gen()` using atomic CAS on heap-allocated counter state, `nft_ng_random_gen()`, and shared dump/type selection helpers. Dependencies/integration: register-store output only; incremental mode is stateful via per-expression heap memory, random mode is stateless aside from config. Risks/study notes: offset/modulus overflow checks are explicit; incremental init seeds the counter to `modulus - 1` so the first generated value is `offset`.
