# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/infcall-nested-structs.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/infcall-nested-structs.c`
Very broad ABI conformance test for passing/returning nested small structs, optionally with empty structs and C++ static members. Important configuration is compile-time `tA`/`tB`, optional `TEST_COMPLEX`, C++ mode, helper macros `MAKE_CHECK_FUNCS`, `REF_VAL`, and `ATTRIBUTE_NOCLONE`; integration role is to let GDB call many functions and validate returned/received nested aggregates against `ref_val_*`. Risks are ABI/compiler sensitivity, especially around empty structs, static data members, inlining, and target-specific small-aggregate rules.
