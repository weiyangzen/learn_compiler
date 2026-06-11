# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/lea1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/lea1.s`
Purpose: GOTPCREL load coverage for functions, commons, and linker-generated `__start_my_section`/`__stop_my_section`. Depends on custom `my_section`, common `bar`, and linker start/stop symbol synthesis. Integration role is validating GOTPCREL handling for section boundary symbols and regular symbols together.
