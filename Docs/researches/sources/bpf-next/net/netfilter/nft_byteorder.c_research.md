# Research: sources/bpf-next/net/netfilter/nft_byteorder.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nft_byteorder.c`
Byte-order conversion expression for register values. `nft_byteorder_eval()` converts 16/32/64-bit chunks between host and network order over `priv->len`, and init enforces presence of all attributes plus legal `op`, `size`, and register bounds. It integrates as a straightforward `nft_expr_type` without fast/offload variants in this file; study note: correctness depends on `len` being a multiple of `size`, but that divisibility is implicit in the loop structure rather than visibly enforced here.
