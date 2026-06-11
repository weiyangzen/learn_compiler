# Research: sources/bpf-next/net/8021q/vlan.h

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/vlan.h`
- Purpose: shared VLAN internal ABI: group lookup structures, inline helpers, feature helpers, and cross-file declarations.
- Important symbols: `struct vlan_group`, `struct vlan_info`, `vlan_proto_idx()`, `vlan_group_{get,set}_device()`, `vlan_find_dev()`, `vlan_tnl_features()`, `vlan_group_for_each_dev`, config-gated GVRP/MVRP wrappers.
- Dependencies: `if_vlan.h`, list/u64 stats headers, many forward declarations.
- Integration role: centralizes how VLAN devices are indexed by protocol and VID using split arrays for O(1) lookup.
- Risks: `vlan_group_set_device()` assumes the per-part array has already been allocated; callers must preallocate via `vlan_group_prealloc_vid()`. `vlan_group_for_each_dev` scans the entire protocol×VID space, which is simple but not cheap.
- Study notes: memory ordering between preallocation and lookup is explicitly paired with `smp_wmb()` / `smp_rmb()`.
