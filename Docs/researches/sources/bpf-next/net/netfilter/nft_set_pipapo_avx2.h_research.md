# Research: sources/bpf-next/net/netfilter/nft_set_pipapo_avx2.h

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_set_pipapo_avx2.h`
- Purpose: small interface layer for the AVX2 PIPAPO implementation, exposing alignment requirements and lookup/estimate entry points when AVX2 is available.
- Important symbols: `NFT_PIPAPO_ALIGN`, forward declaration of `struct nft_pipapo_match`, `nft_pipapo_avx2_estimate()`, `pipapo_get_avx2()`.
- Dependencies/integration: depends on x86 FPU/xstate headers and is included by both generic and AVX2 PIPAPO code.
- Risks: like `nft_set_pipapo.h`, the visible include guard lacks the matching `#define _NFT_SET_PIPAPO_AVX2_H`, so repeated inclusion protection is incomplete.
- Study notes: this header is intentionally tiny; almost all real logic lives in the `.c` file and the generic PIPAPO header.
