# Research: sources/bpf-next/include/net/netfilter/nf_flow_table.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_flow_table.h`
Defines the core netfilter flow-table data model for software fastpath and hardware offload: `nf_flowtable`, `nf_flowtable_type`, `flow_offload`, tuple/hash wrappers, route descriptors, and hook/offload entry points. It depends on conntrack, flow dissector, dst, PPPoE, and per-net flow-table stats; notable inline logic includes callback registration under `flow_block_lock`, PPPoE inner-protocol parsing, jiffies-based timeout math, and many alignment/bitfield assumptions that are easy to misuse when extending tuple keys or offload state.
