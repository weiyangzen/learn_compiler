# Research: sources/binutils-gdb/gold/testsuite/protected_main_1.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/protected_main_1.cc`
Purpose: main executable for the protected-symbol success case. It imports `t1`, `t2`, `f2`, and `get_f2_addr`, then asserts both tests pass and `&f2 == get_f2_addr()`; integration is runtime proof of protected binding/address rules. Risk/study: relies on the shared library providing the expected internal binding.
