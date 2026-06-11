# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/store.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/store.c`
Purpose: extensive “store into register-resident value” test across scalars, structs, and bitfields. It defines `add_*` and `wack_*` functions for many scalar types using `register` parameters/locals, struct-return helpers `add_struct_*`/`wack_struct_*`, and bitfield-return helpers `wack_field_*`; `main` calls all of them in current-frame and up-frame scenarios. Risk/study note: heavily ABI/compiler dependent, especially where register allocation, small-struct returns, and bitfield packing differ.
