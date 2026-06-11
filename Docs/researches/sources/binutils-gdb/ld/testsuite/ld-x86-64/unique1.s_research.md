# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/unique1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/unique1.s`
Purpose: defines weak `bar` as `@gnu_unique_object` data and references it via GOTPCREL from `foo`-adjacent code. Integration role is testing unique-object symbol semantics with GOT access. Study note: `gnu_unique_object` binding is rarer than weak/global and can affect dynamic resolution.
