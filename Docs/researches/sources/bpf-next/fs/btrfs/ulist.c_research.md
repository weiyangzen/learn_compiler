# Research: sources/bpf-next/fs/btrfs/ulist.c

Source group: `group-003548-403150f49bef`
Grouped report: `Docs/researches/groups/group-003548-403150f49bef_research.md`

## `sources/bpf-next/fs/btrfs/ulist.c`
Purpose: implements `ulist`, a small Btrfs utility container for unique `u64` keys plus optional `u64` aux data, optimized for insert/search uniqueness with simple iteration.

Important symbols/configuration: `ulist_init()`, `ulist_release()`, `ulist_reinit()`, `ulist_alloc()`, and `ulist_free()` manage lifecycle. Internally it uses an rbtree for uniqueness (`ulist_rbtree_search()`, `_insert()`, `_erase()`) and a linked list for iteration order. `ulist_prealloc()` stores one spare node to reduce allocation failure risk. `ulist_add()` delegates to `ulist_add_merge()`, which returns `1` on insert, `0` on already present, and `-ENOMEM` on failure. `ulist_del()` removes only when both `val` and `aux` match. `ulist_next()` supports enumeration while permitting concurrent additions by following the list.

Dependencies: Linux slab/list/rbtree APIs and `messages.h` for `ASSERT`/`BUG_ON`.

Integration role: generic helper for graph/tree traversals where revisiting the same logical address or object must be avoided without recursion; the comments explicitly frame Btrfs tree enumeration use.

Risks: no internal locking, so callers must serialize writers and readers appropriately. Iteration order is unspecified and not sorted. Duplicate `val` drops new `aux`, which matters if callers assume aux updates. Preallocation only covers one node.

Study notes: the design trades ordering guarantees for O(log n) uniqueness plus appendable enumeration. The rbtree comparator returns inverted signs relative to typical ascending code; that is harmless with the helper APIs but worth noticing.
