# Research: sources/bpf-next/include/linux/mempolicy.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mempolicy.h`
Defines NUMA memory policy objects and APIs when `CONFIG_NUMA` is enabled. Core visible structures are `struct mempolicy`, `shared_policy`, `sp_node`, and helpers for refcounting, duplication, equality, VMA/task policy lookup, rebinding, migration, and parsing/stringification.
Dependencies include task/mm/VMA structures, nodemasks, rbtree, and UAPI mempolicy constants. Integration role is per-task/per-VMA NUMA placement policy; risks are largely semantic: shared policies need conditional refs, interleave state depends on address/index tracking, and the header’s stubbed-out non-NUMA mode means many callers must tolerate `NULL`/default-policy behavior.
