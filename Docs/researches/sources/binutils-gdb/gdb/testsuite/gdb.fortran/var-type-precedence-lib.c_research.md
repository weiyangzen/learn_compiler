# Research: sources/binutils-gdb/gdb/testsuite/gdb.fortran/var-type-precedence-lib.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.fortran/var-type-precedence-lib.c`
Tiny library defining `struct type_shadowing_var`, a static global instance, and `fortran_var_type_order_test` that touches the struct so it appears in debug info. This exists to create a deliberate collision between a C type name and a Fortran variable name; the main study note is that the write to `global_conflicting_var.value` is only there to force retention.
