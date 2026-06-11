# Research: sources/bpf-next/net/ceph/string_table.c

Source group: `group-004045-e3b09b21bd0e`
Grouped report: `Docs/researches/groups/group-004045-e3b09b21bd0e_research.md`

## `sources/bpf-next/net/ceph/string_table.c`
Purpose: global deduplicating string intern table for `struct ceph_string`, protected by a spinlock and indexed by rbtree.

Important symbols/configuration: `ceph_find_or_create_string`, `ceph_release_string`, `ceph_strings_empty`, global `string_tree` and `string_tree_lock`.

Dependencies: Ceph string comparison/ref helpers and RCU free path. Used indirectly by object locator namespace handling (`pool_ns`) across Ceph code, including request target setup.

Integration role: reduces duplicate namespace/string allocations and provides shared refcounted string lifetime.

Risks: global mutable singleton means contention is possible; insertion/retry path handles races with concurrently dying nodes via `kref_get_unless_zero`; correctness depends on removing dead nodes before reusing equal strings.

Study notes: the interesting part is the two-phase lookup/insert with retry around zero-ref race windows.
