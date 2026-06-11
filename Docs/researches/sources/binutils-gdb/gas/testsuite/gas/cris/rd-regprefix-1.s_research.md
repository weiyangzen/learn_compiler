# Research: sources/binutils-gdb/gas/testsuite/gas/cris/rd-regprefix-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-regprefix-1.s`
Purpose: mixed-mode register-prefix readback test toggling `.syntax no_register_prefix` and `.syntax register_prefix`. It deliberately includes ambiguous tokens (`r5`, `r10`, `ibr`, `srp`, `r16`) to show how the parser reinterprets them under each mode. Study note: useful map of prefix-driven ambiguity resolution.
