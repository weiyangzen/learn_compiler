# Research: sources/bpf-next/net/netfilter/nf_tables_core.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nf_tables_core.c`
Core nftables datapath evaluator. `nft_do_chain()` walks `nft_rule_blob` rules and expressions, uses inlined fast ops (`nft_cmp_fast_eval`, `nft_cmp16_fast_eval`, `nft_bitwise_fast_eval`, `nft_payload_fast_eval`), manages `NFT_JUMP`/`NFT_GOTO` with `nft_jumpstack`, emits trace via `nft_trace_*`, and updates base-chain counters through the `nft_counters_enabled` static key. Integration points are expression/object registration in `nf_tables_core_module_init()`, retpoline-aware `expr_call_ops_eval()`, and base-chain policy enforcement at chain end; risks/study notes: verdict transitions are subtle (`NFT_BREAK` resets to continue, `NF_DROP` becomes `NF_DROP_REASON`), payload fast-path must validate bounds/L4 presence, and jump-stack overflow hard-drops.
