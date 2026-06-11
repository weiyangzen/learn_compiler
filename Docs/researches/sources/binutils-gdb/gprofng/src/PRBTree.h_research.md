# Research: sources/binutils-gdb/gprofng/src/PRBTree.h

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/PRBTree.h`
Declares the persistent red-black tree structure and its internal `LMap` node format. Important configuration is `NPTRS` (set to 5), which trades memory for fewer full node copies by allowing several timestamped child pointers per node before path-copying kicks in.

The public API is intentionally small: insert, remove, three lookup modes, and `values()`. Study note: the timestamp monotonicity rule is part of the contract even though it is enforced only by returning `false` on out-of-order updates.
