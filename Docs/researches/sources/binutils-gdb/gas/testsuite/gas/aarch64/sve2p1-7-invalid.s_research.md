# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-7-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-7-invalid.s`
Negative tests for `pmov` in both directions (predicate↔vector), covering wrong register classes, missing qualifiers, illegal indices, out-of-range predicates, and use of scalar GPR syntax. This file is important because `pmov` has asymmetric legal forms depending on element size and direction.
