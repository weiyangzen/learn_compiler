# Research: sources/binutils-gdb/gold/testsuite/dwp_test_1.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/dwp_test_1.cc`
One half of the DWP/two-file C++ test, implementing many cross-TU reference cases: code-to-code, code-to-data, data-to-data, function pointers, inline address equality, and string constant comparisons. Important symbols are `p6/p7/p8/p9/pfn`, `f11a`, `t12`..`t18`; study it as high-level source corresponding to the generated `.s` DWO fixtures.
