# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/mapping4.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mapping4.s`
Section-switching mapping test: code in `.text`, data in `.data`, then back to `.text`. The important behavior is correct restart of code mapping after returning from data.
