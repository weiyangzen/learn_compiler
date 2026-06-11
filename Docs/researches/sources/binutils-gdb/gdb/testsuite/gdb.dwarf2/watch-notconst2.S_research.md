# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/watch-notconst2.S

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/watch-notconst2.S`
Generated optimized 32-bit x86 assembly for `f`, with the critical content being `.debug_loc` for local `x`: first a literal `5` via `DW_OP_lit5`/`DW_OP_stack_value`, then `%ebx` via `DW_OP_reg3` after reassignment. It depends on the companion C logic and external `g`, and its role is to present GDB with a non-constant-then-register-backed optimized variable; the risk is exactly the kind of optimization-dependent DWARF fragility the test wants to catch.
