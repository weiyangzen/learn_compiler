# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-9a.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-9a.c`
Conflict-style driver where the main TU defines `char bar[20]` but expects external `bar_size` to equal `20`. This is likely checking how `bar@SIZE` resolves when another TU has an incompatible declaration/definition. Integration depends on companion `size-9b.c`. Risk/study: this is a symbol-size mismatch scenario, so linker behavior is the real subject.
