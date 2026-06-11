# Research: sources/bpf-next/net/netfilter/nft_range.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_range.c`
- Purpose: implements the nftables `range` expression, comparing a register value against inclusive lower/upper bounds and supporting EQ/NEQ semantics.
- Important symbols: `struct nft_range_expr`, `nft_range_eval()`, `nft_range_init()`, `nft_range_dump()`, `nft_range_type`.
- Dependencies/integration: depends on nft register load parsing, nested `NFTA_RANGE_FROM_DATA` / `TO_DATA`, and generic `nft_data_init()` / `nft_data_dump()` helpers.
- Risks: comparisons are raw `memcmp()` over packed register/data bytes, so behavior is bytewise rather than type-aware; only equal-length value payloads are accepted; unsupported op values fail init.
- Study notes: `NFT_RANGE_EQ` means “inside interval”, `NFT_RANGE_NEQ` means “outside interval”; there is no separate ordering normalization, so callers must provide `from <= to` in the intended byte order.
