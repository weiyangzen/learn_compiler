# Research: sources/bpf-next/lib/klist.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/klist.c`
- Purpose: reference-counted linked-list abstraction that supports safe iteration while nodes are inserted/removed concurrently.
- Important symbols/config: `klist_init`, add helpers, `klist_del`, `klist_remove`, iterator init/next/prev/exit; lowest bit of `n_klist` marks `KNODE_DEAD`.
- Dependencies: `kref`, `list_head`, spinlocks, scheduler sleep/wake primitives.
- Integration role: used where plain lists are unsafe because iterators must hold nodes alive through traversal and removal.
- Risks: deletion is two-phase: mark dead, then actual unlink on final ref release. `klist_remove()` blocks uninterruptibly until wakeup; misuse of `get/put` callbacks or embedded object lifetime can deadlock or leak.
- Study notes: iterator movement decrements the previous node’s ref while holding the list lock, then calls the external `put` callback after unlocking.
