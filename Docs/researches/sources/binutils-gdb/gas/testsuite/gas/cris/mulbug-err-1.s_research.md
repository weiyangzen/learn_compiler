# Research: sources/binutils-gdb/gas/testsuite/gas/cris/mulbug-err-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/mulbug-err-1.s`
Purpose: alignment-warning/error coverage for multiply instructions at hardware-bug-prone locations under `--emulation=criself`. Multiple executable sections with different `.p2align`/`.p2alignw` patterns place `muls`/`mulu` at safe and unsafe offsets. Integration role: target-specific hazard detection coupled to section alignment and instruction position.
