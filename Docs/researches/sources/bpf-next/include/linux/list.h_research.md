# Research: sources/bpf-next/include/linux/list.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/list.h`
- Purpose: core intrusive circular doubly-linked list plus `hlist` primitives used pervasively across the kernel.
- Important symbols: `LIST_HEAD`, `INIT_LIST_HEAD`, mutation helpers (`list_add`, `list_del`, `list_move`, `list_splice*`, `list_cut_*`), traversal macros (`list_for_each*`, `list_for_each_entry*`), entry conversion macros (`list_entry`, `list_first_entry`, etc.), `hlist_*` counterparts.
- Dependencies/integration: builds on `container_of`, `WRITE_ONCE`/`READ_ONCE`, poison pointers, memory barriers, and optional hardening/debug via `CONFIG_LIST_HARDENED` and `CONFIG_DEBUG_LIST`.
- Risks/study notes: correctness depends on embedding `struct list_head`/`hlist_node` in parent objects and maintaining lifetime externally; “safe” iterators only protect against current-node removal, not arbitrary concurrent mutation; `list_empty_careful()` has a very narrow synchronization contract.
