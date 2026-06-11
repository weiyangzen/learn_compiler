# Research: sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32-l3.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-v32-l3.s`
Purpose: explicit `.arch v32` coverage for `lapcq` and `bsr`, with a nearby target `y` to keep `lapcq` in range. Integration role: positive test for short-form PC load. Risk: range tightness matters if instruction sizes change.
