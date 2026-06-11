# Research: sources/bpf-next/mm/hugetlb_internal.h

Source group: `group-004000-3b3fdab236c8`
Grouped report: `Docs/researches/groups/group-004000-3b3fdab236c8_research.md`

## `sources/bpf-next/mm/hugetlb_internal.h`
- Purpose: small internal helper header for hugetlb runtime decisions and exported intra-mm helpers.
- Important symbols: `hstate_is_gigantic_no_runtime()`, node-rotation helpers for balanced per-node allocate/free, iterator macros `for_each_node_mask_to_alloc` and `for_each_node_mask_to_free`, plus prototypes for pool mutation and sysfs/sysctl entry points.
- Dependencies: `struct hstate`, nodemask helpers, public hugetlb headers, hugetlb cgroup types.
- Integration role: shared glue between core, sysfs, and sysctl code; especially important for node-balanced pool growth/shrink logic.
- Risks: iteration helpers mutate “next node” state as a side effect, so callers rely on that round-robin behavior for balancing; the “gigantic without runtime support” check gates many slow/error paths elsewhere.
- Study notes: this file is mostly policy shorthand. Reading it early helps decode the allocation/free loops in `hugetlb.c`.
