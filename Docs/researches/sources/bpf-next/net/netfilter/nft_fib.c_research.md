# Research: sources/bpf-next/net/netfilter/nft_fib.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_fib.c`
Purpose: shared init/validate/dump/store helpers for FIB lookup expressions, leaving actual IPv4/IPv6 route lookups to backend files. Important symbols are exported `nft_fib_policy`, `nft_fib_validate()`, `nft_fib_init()`, `nft_fib_dump()`, and `nft_fib_store_result()`. Dependencies/integration: enforces flag/result combinations and hook legality for downstream inet/netdev `fib` expressions. Risks/study notes: semantic validation is mostly here, especially mutual exclusion of saddr/daddr and iif/oif flags plus result-dependent register sizes.
