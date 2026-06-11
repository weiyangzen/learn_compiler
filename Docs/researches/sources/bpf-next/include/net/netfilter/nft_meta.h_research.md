# Research: sources/bpf-next/include/net/netfilter/nft_meta.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nft_meta.h`
Declares the nftables metadata expression layout and its init/dump/eval/destroy/validate operations for both get and set variants, plus inner-tunnel evaluation support. The key symbols are `struct nft_meta` and the `dreg`/`sreg` union; the main study risk is confusing read-style and write-style expressions because the same storage type serves both.
