# Research: sources/bpf-next/net/netfilter/nft_fib_inet.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_fib_inet.c`
Purpose: NFPROTO_INET frontend for `"fib"` that dispatches to IPv4 or IPv6 backend evaluators based on `nft_pf(pkt)`. Important symbols are `nft_fib_inet_eval()` and the registered `nft_fib_inet_type` using shared `nft_fib_init/dump/validate`. Dependencies/integration: calls external `nft_fib4_eval*` / `nft_fib6_eval*` helpers and inherits validation/policy from `nft_fib.c`. Risks/study notes: unknown protocol family drops the packet (`NF_DROP`), unlike some other nft expressions that break, so this distinction matters when comparing behavior.
