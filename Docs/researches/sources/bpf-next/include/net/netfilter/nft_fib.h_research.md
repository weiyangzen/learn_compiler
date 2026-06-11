# Research: sources/bpf-next/include/net/netfilter/nft_fib.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nft_fib.h`
Defines the private state and API for nftables FIB expressions, including fast-skip heuristics for loopback or already-routed local receive traffic and helpers to resolve l3mdev master ifindex. Integration is with nftables expression evaluation, and the main risk is over-assuming `nft_fib_can_skip()` applicability since it is intentionally limited to a small subset of hook points and socket states.
