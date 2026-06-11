# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/included.h

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/included.h`
Defines global `int integer;` in a header, intentionally causing definition-through-include behavior. Study note: this is exactly the kind of pattern used to stress source/header symbol ownership and could create ODR/multiple-definition issues if included elsewhere.
