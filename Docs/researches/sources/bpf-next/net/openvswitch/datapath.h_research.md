# Research: sources/bpf-next/net/openvswitch/datapath.h

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/openvswitch/datapath.h`
Purpose: shared internal definitions for OVS datapaths, per-packet control blocks, upcall metadata, deferred-action storage, and helper macros. Important symbols: `struct datapath`, `struct ovs_skb_cb`/`OVS_CB`, `struct dp_upcall_info`, `struct ovs_net`, `struct ovs_frag_data`, deferred-action FIFO constants, `ovs_lock()/unlock()`, RCU dereference helpers, and datapath/vport lookup inlines. Dependencies/integration: this header is the glue between the OVS fast path (`actions.c`, `datapath.c`) and ancillary pieces like vports, meters, and conntrack. Risks/study notes: `OVS_CB` layout must fit inside `skb->cb`; the header documents the locking model indirectly through helper macros, so understanding `ASSERT_OVSL`, RCU expectations, and per-CPU recursion storage is essential before touching fast-path code.
