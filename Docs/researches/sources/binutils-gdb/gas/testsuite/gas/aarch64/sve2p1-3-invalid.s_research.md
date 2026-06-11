# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-3-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-3-invalid.s`
Negative `extq` file covering wrong source element types, illegal immediates, and invalid `movprfx` pairings. The interesting rule is that `movprfx` must prepare the same destination and compatible source shape.
