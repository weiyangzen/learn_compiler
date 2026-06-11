# Research: sources/bpf-next/net/netfilter/nft_limit.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_limit.c`
Purpose: token-bucket rate limiting for packets or packet-bytes, exposed both as expression and object. Important symbols are generic `nft_limit_eval()` over a shared mutable bucket, packet-specific `cost` precomputation, bytes-mode cost from `skb->len`, and object/expression op selection by `NFTA_LIMIT_TYPE`. Dependencies/integration: uses `ktime_get_ns()`, spinlocks, overflow-checked unit/rate math, and supports invert semantics. Risks/study notes: byte mode multiplies `nsecs * len` before division, so overflow checks during init matter; clone resets runtime bucket state rather than copying live token depletion.
