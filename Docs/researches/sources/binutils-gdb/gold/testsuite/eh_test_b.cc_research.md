# Research: sources/binutils-gdb/gold/testsuite/eh_test_b.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/eh_test_b.cc`
Defines `foo()`, the same template instantiation as `eh_test_a.cc`, and a `main()` that throws/catches an `int`. This is the actual runtime EH test; the duplicated template instantiation likely exercises frame/header merging around multiple TUs.
