# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-index-many-types-3.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-index-many-types-3.c`
Complements the previous TU with a different `woof_t`, a concrete `bar_t`, and implementations of `bar_func_b`, `baz_func_b`, and `foo_func_b`. Integration role is to force GDB index logic to differentiate same-named or related symbols across files; risk is only symbol/type ambiguity, which is the test target.
