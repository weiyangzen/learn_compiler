# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/rvalue-ref-types.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/rvalue-ref-types.cc`
Purpose: rvalue-reference counterpart to `ref-types.cc`. `main` sets up rvalue refs to scalar, pointer, and array types using `std::move`; `main2` binds temporaries to rvalue refs of many primitive types. Integration role is type-printing and value-inspection coverage for `T&&`.
