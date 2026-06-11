# Research: sources/bpf-next/net/ipv4/netfilter/nft_fib_ipv4.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nft_fib_ipv4.c`
- Purpose: nftables IPv4 `fib` expression backend for route/interface/address-type queries.
- Important symbols: `get_saddr()` suppresses unusable multicast/broadcast/zeronet source values; `nft_fib4_eval_type()` computes address type via `inet_dev_addr_type`/`inet_addr_type_dev_table`; `nft_fib4_eval()` performs `fib_lookup()` and stores OIF/OIFNAME-style results through `nft_fib_store_result`; `nft_fib4_select_ops()` selects full-route vs addrtype ops based on `NFTA_FIB_RESULT`.
- Dependencies/configuration: tied to generic nft fib helpers (`nft_fib_init`, `nft_fib_dump`, `nft_fib_validate`, `nft_fib_store_result`), route lookup APIs, flowi4 construction, and nft packet metadata flags like `NFTA_FIB_F_IIF/OIF/DADDR/MARK`.
- Integration role: expression module registered as IPv4 `fib`, used by rulesets that need policy decisions based on FIB resolution or address classification.
- Risks: packet header pull failure yields `NFT_BREAK`; route lookup intentionally avoids setting `flowi4_oif` and filters device after lookup, which is subtle; zeronet/local multicast special cases can short-circuit normal lookup behavior.
- Study notes: there are two distinct semantics here: addrtype evaluation and actual FIB lookup. The `select_ops` split is the key architectural decision.
