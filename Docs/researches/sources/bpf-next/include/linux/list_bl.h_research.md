# Research: sources/bpf-next/include/linux/list_bl.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/list_bl.h`
- Purpose: bit-locked hash-list variant where the low bit of the head pointer stores a lock, reducing memory footprint for scalable hash tables.
- Important symbols: `struct hlist_bl_head`, `struct hlist_bl_node`, `LIST_BL_LOCKMASK`, helpers like `hlist_bl_first`, `hlist_bl_set_first`, add/delete operations, and lock wrappers `hlist_bl_lock/unlock/is_locked`.
- Dependencies/integration: depends on regular list helpers and `bit_spinlock`; intended for hash-table heads where a per-bucket lock must be colocated with the first pointer.
- Risks/study notes: pointer low-bit encoding assumes alignment; head updates must preserve the lock bit, hence the special `WRITE_ONCE` patterns; misuse of raw pointer assignments would corrupt either the lock state or the list.
