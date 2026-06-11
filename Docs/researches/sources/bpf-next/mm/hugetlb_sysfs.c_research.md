# Research: sources/bpf-next/mm/hugetlb_sysfs.c

Source group: `group-004000-3b3fdab236c8`
Grouped report: `Docs/researches/groups/group-004000-3b3fdab236c8_research.md`

## `sources/bpf-next/mm/hugetlb_sysfs.c`
- Purpose: sysfs interface for per-hstate and per-node HugeTLB attributes, including demotion controls.
- Important symbols/configuration: global `hugepages_kobj`, per-hstate `hstate_kobjs[]`, attribute groups for counts and demotion, NUMA-only per-node `node_hstate` objects, and `hugetlb_sysfs_add_hstate()` / `hugetlb_register_node()`.
- Dependencies: hugetlb core counters and resize helpers, vmemmap/demotion helpers, node device/kobject infrastructure, NUMA node enumeration.
- Integration role: exposes runtime introspection and control such as `nr_hugepages`, `free_hugepages`, `resv_hugepages`, `surplus_hugepages`, `nr_overcommit_hugepages`, `demote`, and `demote_size` for each hugepage size and optionally each node.
- Risks: sysfs writes can trigger heavy pool mutation and demotion; per-node and global views share the same underlying hstate accounting; demotion availability depends on `h->demote_order`, which is computed in core init and mutable later via sysfs.
- Study notes: sysfs and sysctl both funnel into the same core resize path. The NUMA path adds a second object hierarchy under node devices rather than duplicating state.
