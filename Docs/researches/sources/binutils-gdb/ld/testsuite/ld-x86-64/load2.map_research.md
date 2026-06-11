# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/load2.map

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/load2.map`
Purpose: linker version/map script exporting only `_start` and making everything else local. Integration role is used with relocation tests to see how symbol visibility affects GOTPCREL processing. Risk/study note: `__start/__stop` linker-generated symbols may behave differently under local/global policy.
