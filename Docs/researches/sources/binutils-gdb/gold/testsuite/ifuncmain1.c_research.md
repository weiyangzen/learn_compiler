# Research: sources/binutils-gdb/gold/testsuite/ifuncmain1.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmain1.c`
Purpose: runtime test for direct calls, function pointers, and visibility on external IFUNCs. Important globals are `foo_ptr`, `foo_procted_ptr`, `ret_foo*`, and helper getters from the companion module; integration is to assert resolver outcomes `-1`, `1`, and `0` across default/hidden/protected cases. Risk/study: typo `foo_procted_ptr` is harmless but easy to trip over when reading.
