# Research: sources/binutils-gdb/gold/testsuite/ifuncmain6pie.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmain6pie.c`
Purpose: PIE-specific STT_GNU_IFUNC test combining direct calls, function-pointer comparisons, and a shared-library reference. It defines local IFUNC `foo` resolving to `one()`, imports `call_foo`/`get_foo_p`/`foo_ptr`, and asserts all routes yield `-30`; integration is a strong end-to-end PIE relocation case. Risk/study: depends on `ifunc_one`’s special PowerPC workaround.
