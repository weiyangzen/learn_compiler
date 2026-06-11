# Research: sources/bpf-next/net/openvswitch/flow_table.h

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/flow_table.h`
- Purpose: declares flow table data structures and APIs.
- Important symbols: `struct mask_cache`, `struct mask_array`, `struct table_instance`, `struct flow_table`, plus lookup/insert/remove/rebalance prototypes.
- Dependencies: includes `flow.h` and core kernel container/networking headers.
- Integration role: shared definition layer for flow-table management across OVS datapath code.
- Risks: `mask_array` and `dp_meters` style flexible arrays use `__counted_by`; consumers must respect `count`/`max`. `mask_cache.cache_size` must remain power-of-two as enforced in implementation.
- Study notes: `ovs_flow_tbl_lookup_stats()` exposes internal mask/cache hit accounting, which is useful for performance analysis.
