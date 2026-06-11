# Research: sources/bpf-next/net/netfilter/nft_set_pipapo.h

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_set_pipapo.h`
- Purpose: shared definitions for the PIPAPO backend, including sizing constants, layout/alignment rules, core structs, and inline helpers for bucket intersection and size estimation.
- Important symbols: `NFT_PIPAPO_*` constants, `union nft_pipapo_map_bucket`, `struct nft_pipapo_field`, `struct nft_pipapo_match`, `struct nft_pipapo`, `struct nft_pipapo_elem`, `pipapo_estimate_size()`, `pipapo_resmap_init()`.
- Dependencies/integration: ties the generic and AVX2 implementations together; field widths are bounded by `struct in6_addr`, concatenation count is tied to `NFT_REG32_COUNT`, and alignment hooks depend on `NFT_PIPAPO_ALIGN`.
- Risks: the include guard is incomplete in the visible file because `#define _NFT_SET_PIPAPO_H` is missing after `#ifndef`; that would make repeated inclusion unsafe unless compensated elsewhere.
- Study notes: `NFT_PIPAPO_RULE0_MAX` and the packed `to/n` mapping bucket layout explain many later overflow checks; the backend is deliberately specialized for concatenated interval sets, not generic single-field sets.
