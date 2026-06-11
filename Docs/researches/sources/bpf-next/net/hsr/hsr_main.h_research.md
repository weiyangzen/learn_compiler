# Research: sources/bpf-next/net/hsr/hsr_main.h

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/hsr/hsr_main.h`
Private HSR/PRP core header: defines protocol timing constants, tag/supervision/RCT wire layouts, port/private state, and protocol-operation vtable. Important symbols are the `hsr_priv` state machine (`ports`, node DBs, timers, sequence numbers, `proto_ops`), packed header structs (`hsr_ethhdr`, `hsr_sup_tag`, `prp_rct`), and helpers that pack/unpack path/LSDU bits and PRP sequence/LSDU checks. It depends on kernel netdevice/SKB/list/RCU/timer facilities plus UAPI HSR definitions, and integrates all HSR source files through shared ABI-sensitive layout and inline parsing helpers. Main risks are bitfield/endian assumptions called out in comments, reliance on packed casts between tag types, and pointer arithmetic over SKB tails for PRP RCT parsing; study this first when tracing on-wire format handling.
