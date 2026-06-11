# Research: sources/binutils-gdb/gas/testsuite/gas/elf/equ-rept.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/equ-rept.s`
Purpose: `.equiv` plus `.rept` interaction test where repeat count `n` is an expression using labels and another `equiv` symbol `null`. Integration role: constant-expression folding before repeat expansion. Study note: `.print` makes the result observable in harness output.
