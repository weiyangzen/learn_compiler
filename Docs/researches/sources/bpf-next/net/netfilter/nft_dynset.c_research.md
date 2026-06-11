# Research: sources/bpf-next/net/netfilter/nft_dynset.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_dynset.c`
Purpose: dynamically create, update, or delete set elements from packet path evaluation, optionally attaching per-element expressions. Important symbols are `nft_dynset_new()`, `nft_dynset_eval()`, `nft_dynset_expr_alloc()`, ext template construction in `priv->tmpl`, and binding lifecycle hooks. Dependencies/integration: depends on mutable sets with `update` support, optional map data, timeout extensions, set-eval capability, and transaction-time set binding/activation APIs. Risks/study notes: this is a high-complexity stateful path with atomic element limits, dynamic expression cloning, and subtle rules around anonymous maps, constant sets, and expression compatibility with `set->exprs`.
