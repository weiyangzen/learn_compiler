# Research: sources/bpf-next/net/netfilter/nft_inner.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_inner.c`
Purpose: provide an `"inner"` wrapper that parses encapsulated packet headers once, caches per-skb tunnel context, and then evaluates an embedded `payload` or `meta` inner expression against that context. Important symbols are `nft_inner_parse_*()` helpers, per-CPU cached `nft_inner_tun_ctx`, the inline `__nft_expr` embedding, and expression-type restriction to `"payload"` or `"meta"`. Dependencies/integration: relies on packet inner offset discovery, GENEVE/GRE/UDP tunnel knowledge, and direct calls into `nft_payload_inner_eval()` / `nft_meta_inner_eval()`. Risks/study notes: parser state caching is performance-motivated but subtle; only `num == 0` is accepted, and support is intentionally narrow to embedded inner-aware expression types.
