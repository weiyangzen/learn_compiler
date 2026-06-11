# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-9-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-9-invalid.s`
Negative tests for `ld1d/ld1w/st1d/st1w` with `.q` destinations/sources, covering bad predicates, illegal bases/indexes, wrong scales, unsupported immediate forms, and incorrect `/z` use on stores. Comments note known FIXME behavior, so this file also tracks current parser bugs and diagnostic quality.
