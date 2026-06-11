# Research: sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-8.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-8.s`
Purpose: compatibility-mode operand rejection for `$usp`, which has incompatible register numbering between v10 and v32. Moves to/from `$usp` and immediate-to-`$usp` must fail in `common_v10_v32`. Integration role: protects ambiguous special-register aliases.
