# Research: sources/bpf-next/include/net/netfilter/nf_tables_offload.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_tables_offload.h`
Defines the nftables hardware-offload translation layer: offload register descriptors, dependency tracking, nftables-specific flow match/rule structures, and helpers/macros to build `flow_rule` matches and actions. It sits between nftables expressions and generic flow offload, and the biggest hazards are keeping `ctx->num_actions` within the target action array, understanding that this header has its own `nft_flow_key` schema separate from `nf_flow_table.h`, and correctly filling masks when using the convenience macros.
