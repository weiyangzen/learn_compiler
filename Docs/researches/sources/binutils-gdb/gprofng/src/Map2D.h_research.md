# Research: sources/binutils-gdb/gprofng/src/Map2D.h

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/Map2D.h`
Defines a 2D abstract map keyed by `(Key1_t, Key2_t)` with `put/get/remove` and relation-aware lookup on the second key only (`REL_EQ*`). `MapType` hints at implementation flavors (`Default`, `Interval`), but no storage or iteration contract is provided here.

This is a pure interface layer with no dependencies beyond the template itself. Risk: callers get no `keySet`/`values` equivalent, so any traversal or ownership semantics must come from concrete subclasses not shown here.
