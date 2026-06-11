# Research: sources/bpf-next/net/netfilter/nft_bitwise.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nft_bitwise.c`
nftables bitwise expression implementation, including fast-path specialization and offload support. Generic `struct nft_bitwise` handles mask/xor, shifts, and boolean ops over register data; init/dump logic validates mutually exclusive attributes and register sizes, while `nft_bitwise_offload()` only supports the mask/xor-in-place form. Integration points are `nft_bitwise_type`, `nft_bitwise_fast_ops` selection for 32-bit mask/xor cases, and flow offload register masks; risks/study notes: shift counts must be `1..31`, boolean ops can source from either `sreg2` or immediate data, and offload rejects nonzero xor or mismatched source/dest registers.
