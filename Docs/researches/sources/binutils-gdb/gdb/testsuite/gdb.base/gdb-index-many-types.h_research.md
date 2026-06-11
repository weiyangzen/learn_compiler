# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-index-many-types.h

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-index-many-types.h`
Shared type/function contract for the many-types test. It forward-declares opaque `foo_t`/`bar_t`, defines concrete `baz_t`, and declares `_a/_b/_c` functions for each; integration role is making some types complete in some TUs and opaque in others, which is central to index/type lookup coverage.
