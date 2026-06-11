# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/classes.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/classes.cc`
Purpose: omnibus C++ debug-info corpus for access control, inheritance, virtual bases, enums, typedefs, static members, and nested types. Symbols/deps: many global objects plus helpers `inheritance1/3`, `enums1`, `use_methods`, `ClassParam`, `Contains_*`, and type-heavy class definitions. Role/risks/notes: this is a data/symbol farm for `classes.exp`; nonportable raw-memory initialization of `g_D`/`g_E` is deliberate and statement order in `enums1` matters.
