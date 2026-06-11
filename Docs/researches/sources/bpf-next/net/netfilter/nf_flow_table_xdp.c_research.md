# Research: sources/bpf-next/net/netfilter/nf_flow_table_xdp.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_flow_table_xdp.c`
- Purpose: maintains an RCU-protected mapping from `net_device *` to `nf_flowtable *` for XDP-based flowtable attachment.
- Important symbols: `nf_flowtable_by_dev()`, `nf_flowtable_by_dev_insert()`, `nf_flowtable_by_dev_remove()`, `nf_flow_offload_xdp_setup()`.
- Key structs/config: hash table keyed by device pointer (`NF_XDP_HT_BITS=4`); each device can map to a list of flowtables, but lookup deliberately returns the first one.
- Dependencies: XDP offload setup path, RCU hash/list primitives, flowtable device bind/unbind commands.
- Integration role: non-HW-offload `nf_flow_table_offload_setup()` delegates here, so XDP mode uses this lightweight binding registry instead of TC callbacks.
- Risks: comment states users should bind a device to only one flowtable; multiple bindings silently prefer first element; delete path relies on `synchronize_rcu()` before freeing an emptied device bucket.
- Study notes: this file is registry glue, not the XDP datapath itself.
