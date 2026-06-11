# Research: sources/bpf-next/net/netfilter/nft_immediate.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_immediate.c`
Purpose: load an immediate nft data value or verdict into a destination register, with special transaction handling for jump/goto chain references and offload translation for accept/drop verdicts. Important symbols are `nft_immediate_init()`, activation/deactivation of bound chains, `nft_immediate_destroy()` cleanup for nested bound chains/rules, and `nft_immediate_offload_verdict()`. Dependencies/integration: uses generic nft data parsing/dumping, chain binding/validation APIs, transaction phases, and flow-offload register state. Risks/study notes: verdict immediates are far more complex than scalar copies; the chain lifecycle logic is subtle and worth studying alongside nft transaction semantics.
