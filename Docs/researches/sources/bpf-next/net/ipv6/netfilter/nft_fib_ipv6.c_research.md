# Research: sources/bpf-next/net/ipv6/netfilter/nft_fib_ipv6.c

Source group: `group-004081-cf274e52cd29`
Grouped report: `Docs/researches/groups/group-004081-cf274e52cd29_research.md`

## `sources/bpf-next/net/ipv6/netfilter/nft_fib_ipv6.c`
- Purpose: nftables IPv6 FIB expression implementation for address-type and output-interface style route lookups.
- Important symbols/config: shared private state is `struct nft_fib`. `nft_fib6_flowi_init()` populates `flowi6` from packet direction and flags like `NFTA_FIB_F_DADDR`, `NFTA_FIB_F_IIF`, `NFTA_FIB_F_OIF`, `NFTA_FIB_F_MARK`.
- Integration role: `nft_fib6_eval_type()` returns a route/address classification such as `RTN_LOCAL`, `RTN_UNICAST`, `RTN_MULTICAST`, `RTN_PROHIBIT`. `nft_fib6_eval()` instead stores an interface result when the resolved next hop matches the requested device context.
- Dependencies: IPv6 fib lookup (`fib6_lookup`), nft core helpers, l3 master device helpers, IPv6 address typing.
- Risks/study notes: there are explicit skips for packets where result is already obvious (`nft_fib_can_skip`) and for a specific ICMPv6 case with unspecified source plus link-local destination. Anycast/local/reject routes are treated specially and may suppress interface result storage.
