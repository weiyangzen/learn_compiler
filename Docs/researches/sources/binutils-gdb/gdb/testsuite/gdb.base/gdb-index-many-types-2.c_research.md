# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-index-many-types-2.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-index-many-types-2.c`
Defines concrete `foo_t` and local `woof_t`, plus implementations of `foo_func_a`, `baz_func_a`, and `bar_func_a`. Dependency is the shared header with forward declarations and `baz_t`; integration role is to create colliding/simple type names across TUs for index lookup and static symbol discovery. Study note: local `woof_func` is intentionally private but injects extra type records.
