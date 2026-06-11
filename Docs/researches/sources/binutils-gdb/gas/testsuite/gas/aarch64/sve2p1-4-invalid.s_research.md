# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-4-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-4-invalid.s`
Extensive negative coverage for `ld1q/ld2q/ld3q/ld4q` and `st1q/st2q/st3q/st4q`, targeting predicate class, register classes, tuple contiguity, offset range, addressing modes, scale correctness, and malformed tuple syntax. This sits deep in the memory-operand parser and is high risk because tuple, predicate, base/index, and scaling rules interact heavily.
