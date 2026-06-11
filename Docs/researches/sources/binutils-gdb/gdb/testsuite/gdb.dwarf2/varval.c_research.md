# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/varval.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/varval.c`
Purpose-built global-data fixture for `DW_OP_GNU_variable_value` tests: `var_a`, `var_b`, `var_p`, and aggregate `var_s` give scalar, pointer, and struct-field targets. `main` only emits `main_label`, so the binary’s value is almost entirely in its globals and their debug info; risk is low, but tests depend on these names and initializers remaining exact.
