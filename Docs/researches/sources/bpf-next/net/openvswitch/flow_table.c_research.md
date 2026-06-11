# Research: sources/bpf-next/net/openvswitch/flow_table.c

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/flow_table.c`
- Purpose: implements OVS flow storage, masked lookup, UFID lookup, mask prioritization, table growth/rehash, and flow object allocation/free.
- Important symbols: `ovs_flow_alloc/free()`, `ovs_flow_tbl_init/destroy/flush/insert/remove()`, `ovs_flow_tbl_lookup[_stats|_exact|_ufid]()`, `ovs_flow_mask_key()`, `ovs_flow_masks_rebalance()`.
- Dependencies: uses `flow.h`, `flow_table.h`, `flow_netlink.h`, `datapath.h`, RCU, per-CPU counters, slab caches, and `jhash`.
- Integration role: core fast-path lookup structure for datapath packet classification. It stores flows by masked key hash and optionally by UFID.
- Risks: heavy RCU/per-CPU concurrency. Mask cache is intentionally approximate and can go stale across mask-array changes. The lookup path assumes BH-disabled access around per-CPU state. Range-based raw memory masking/hashing depends on exact struct alignment/layout from `flow.h`.
- Risks: mask array rebalance changes mask order based on usage counters; fairness logic uses zero-baselines rather than resetting per-CPU counters directly.
- Study notes: there are two hash tables: one for masked key lookup and one for UFID lookup. `stats[0]` storage is colocated after `struct sw_flow`, and `cpu_used_mask` points into the trailing allocation.
