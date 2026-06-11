# Research: sources/bpf-next/include/linux/llist.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/llist.h`
- Purpose: lockless singly linked list for multi-producer/some-consumer patterns.
- Important symbols: `struct llist_head/node`, init helpers, `llist_on_list`, iteration macros over detached nodes, `llist_add[_batch]`, `llist_del_all`, `llist_del_first`, `llist_del_first_this`, `llist_reverse_order`.
- Dependencies/integration: uses atomic primitives such as `try_cmpxchg` and `xchg`; intended for low-overhead enqueue/dequeue paths, including IRQ/NMI-constrained code subject to arch support.
- Risks/study notes: concurrency matrix in the header is essential: `del_first` with multiple consumers needs external locking; traversal is only safe after detaching nodes from the shared list.
