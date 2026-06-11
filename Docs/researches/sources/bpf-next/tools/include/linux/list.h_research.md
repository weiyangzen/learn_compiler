# Research: sources/bpf-next/tools/include/linux/list.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/list.h`
Purpose: intrusive doubly linked list and hlist implementation copied for tools. Important symbols: `list_head`/`hlist_head` helpers, mutators (`list_add`, `list_del`, `list_move`, `list_splice`, `hlist_add_head`, `hlist_del_init`), predicates (`list_empty`, `list_is_singular`, `hash_hashed` via hlist), and a large iterator family. Dependencies/integration: depends on `types.h`, `poison.h`, `kernel.h`, and `compiler.h`; this is foundational infrastructure for many other headers including hashtables. Risk/study note: many macros assume non-empty lists or stable topology, and concurrency/locking semantics are entirely the caller’s job despite some `WRITE_ONCE` use.
