# Research: sources/bpf-next/net/netfilter/nf_flow_table_core.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_flow_table_core.c`
- Purpose: core flowtable object lifecycle for netfilter flow offload: allocate from conntrack, attach routing metadata, hash/lookup two directional tuples, refresh/GC, NAT port fixups, and module/per-net setup.
- Important symbols: `flow_offload_alloc()`, `flow_offload_route_init()`, `flow_offload_add()`, `flow_offload_lookup()`, `flow_offload_teardown()`, `nf_flow_table_gc_run()`, `nf_flow_table_init()/free()`, `nf_flow_table_cleanup()`, `nf_flow_table_net_ops`, `nf_flow_table_module_init()`.
- Configuration/data model: one `flow_offload` stores original+reply `tuplehash[]`; `nf_flow_offload_rhash_params` hashes tuple bytes up to `__hash`; global `flowtables` list and `flowtable_lock` track all tables; `flow_offload_cachep` is the slab cache.
- Dependencies: conntrack state/timeouts, routing `dst_entry`, per-proto TCP/UDP timeout tables, `rhashtable`, delayed workqueue GC, optional HW offload hooks, procfs stats init, BPF registration.
- Integration role: this is the shared substrate used by family-specific hooks and hardware/XDP backends; it is the module that ties per-flow software forwarding, HW offload, teardown, and per-net accounting together.
- Risks: teardown/GC/HW-offload flag interactions are subtle; dual-hash insertion/removal must stay symmetric; `flow_offload_fixup_ct()` repairs conntrack after bypass and is easy to regress; route ownership differs by `xmit_type`, so `dst_release()` balance matters.
- Study notes: trace `flow_offload_alloc -> route_init -> add -> lookup/refresh -> teardown/free`; pay attention to timeout extension (`nf_flow_table_extend_ct_timeout`) and how NAT is represented only as flags plus tuple rewriting helpers.
