# Research: sources/bpf-next/include/net/netfilter/nf_tables_core.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_tables_core.h`
Declares the built-in nftables expression/object types, fast expression private layouts (`nft_bitwise_fast_expr`, `nft_cmp_fast_expr`, etc.), set backend types/lookups, and shared eval helpers used by the core interpreter and fast paths. The notable dependency is on `nf_tables.h`; fast structs here are effectively internal ABI between init/dump/eval code, and the retpoline-configured lookup declarations show that indirect-call mitigation affects how set lookup dispatch is arranged.
