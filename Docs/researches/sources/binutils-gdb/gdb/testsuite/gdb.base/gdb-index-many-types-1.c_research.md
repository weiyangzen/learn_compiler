# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-index-many-types-1.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-index-many-types-1.c`
Front-end TU for many-type-index tests. It includes `gdb-index-many-types.h`, calls six externally defined functions in `main`, and defines the `_c` variants for `foo_t`, `bar_t`, and `baz_t`; integration role is creating one slice of type/function symbol coverage across multiple TUs. Risk is low; the void-casts exist only to keep parameter types present in debug info.
