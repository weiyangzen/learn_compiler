# Research: sources/bpf-next/drivers/hv/mshv_debugfs.c

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_debugfs.c`
Purpose: builds `/sys/kernel/debug/mshv` and exposes Hyper-V stats pages for hypervisor, logical processors, partitions, and VPs.

Important symbols/configuration: root globals track debugfs dentries and mapped stats pages; `NUM_STATS_AREAS` assumes only `SELF` and `PARENT`; stats printers choose `PARENT` values first and fall back to `SELF` when zero for VP/partition data. Mapping helpers call `hv_map_stats_page()` / `hv_unmap_stats_page()` using typed `hv_stats_object_identity` unions. Root-partition-only sections expose hypervisor and logical-processor stats; parent partition stats are always created.

Dependencies/integration: includes `mshv_debugfs_counters.c` directly under `MSHV_DEBUGFS_C`, depends on `mshv_root.h` for partition/VP objects and `is_l1vh_parent()`, and uses online CPU iteration plus `hv_vp_index[idx]` to map parent VPs.

Risks: ownership/lifetime is subtle because `i_private` stores allocated `struct hv_stats_page **` arrays that are reclaimed in remove helpers. Error unwinding is extensive and easy to regress. There is a likely bug in `mshv_debugfs_parent_partition_create()`: partial unwind calls `parent_vp_debugfs_remove(i, parent_vp_stats[i])` using CPU index `i`, while creation used `hv_vp_index[idx]`; if `hv_vp_index` differs from CPU number, unmapping may use the wrong VP index.

Study notes: this file is mostly resource choreography; understanding it requires following `hv_map_stats_page()` semantics, especially the “PARENT may return NULL on older hypervisors” fallback.
