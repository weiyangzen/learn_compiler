# Research: sources/binutils-gdb/gas/testsuite/gas/i386/cond.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/cond.s`
Purpose: expression parser test for boolean and comparison operators in immediates. The file assigns results of `!`, `<>`, `!=`, `==`, `<`, `<=`, `>`, and `>=` directly into registers, so GAS must constant-fold them correctly. Risk is precedence or alternate-operator regressions.
