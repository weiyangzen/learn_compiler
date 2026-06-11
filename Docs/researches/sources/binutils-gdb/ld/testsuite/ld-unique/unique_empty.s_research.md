# Research: sources/binutils-gdb/ld/testsuite/ld-unique/unique_empty.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-unique/unique_empty.s`
Consumer-side unique-symbol test referencing `b_val` from `main` without defining it locally. Purpose is linking against a shared/provider object that exports a GNU unique symbol. Integration is with `unique_shared.s`. Study note: the object itself is “empty” except for the reference.
