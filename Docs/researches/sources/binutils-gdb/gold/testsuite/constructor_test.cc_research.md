# Research: sources/binutils-gdb/gold/testsuite/constructor_test.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/constructor_test.cc`
Constructor/destructor ordering test using globals `c1v`, `c2v1`, `c2v2`, counters, and `atexit`. It checks that constructors, `atexit` handlers, and destructors unwind in the expected order; study the assertions in `c1::~c1` and `atexit_function` for the actual contract.
