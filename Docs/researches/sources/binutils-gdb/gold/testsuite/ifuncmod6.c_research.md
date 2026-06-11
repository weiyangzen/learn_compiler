# Research: sources/binutils-gdb/gold/testsuite/ifuncmod6.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmod6.c`
Purpose: shared-library consumer of a PIE-defined IFUNC symbol. It exports `get_foo_p()` returning imported `foo_ptr` and `call_foo()` calling imported `foo`; integration is to prove shared objects can reference IFUNC definitions in the main PIE. Risk/study: relies on cross-DSO IFUNC relocation order.
