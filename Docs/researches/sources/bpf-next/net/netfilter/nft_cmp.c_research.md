# Research: sources/bpf-next/net/netfilter/nft_cmp.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nft_cmp.c`
Comparison expression implementation with generic, 32-bit fast, and 16-byte fast variants plus flow offload. `nft_cmp_eval()` sets `NFT_BREAK` on mismatch for equality/inequality/ordering ops; `nft_cmp_select_ops()` chooses specialized forms for EQ/NEQ over short or aligned data, and offload writes keys/masks into `nft_flow_rule` while respecting register endianness metadata. Dependencies include nft data/register parsing and flow dissector key layout; risks/study notes: fast-path masks are endian-aware, offload only supports equality-style matches in practice, and some metadata matches (for example non-Ethernet ingress iftype) are explicitly rejected.
