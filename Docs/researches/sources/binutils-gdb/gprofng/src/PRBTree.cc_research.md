# Research: sources/binutils-gdb/gprofng/src/PRBTree.cc

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/PRBTree.cc`
Implements a persistent red-black tree keyed by address (`Vaddr`) and versioned by timestamp (`hrtime_t`). The design stores up to `NPTRS` timestamped child-pointer versions per node, snapshots historical roots in `roots`/`times`, supports monotonic-time `insert()` and `remove()`, and offers floor/ceiling/exact lookup through `locate()`, `locate_up()`, and `locate_exact_match()`.

This is an algorithmically interesting utility used for time-versioned searches without mutating older tree versions. Visible risks: `values()` caches the node-item list once and never invalidates it after later inserts/removes, `ASSERT` is compiled out, and the container is fully `void*`-based with no type safety.
