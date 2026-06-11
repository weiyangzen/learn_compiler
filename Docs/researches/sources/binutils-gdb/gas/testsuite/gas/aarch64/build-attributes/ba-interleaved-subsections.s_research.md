# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/build-attributes/ba-interleaved-subsections.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/build-attributes/ba-interleaved-subsections.s`
Tests that AEABI subsection state survives interleaving among multiple subsection names while preserving previously declared comprehension/encoding. Integration role is state-management coverage for attribute emission; risk is subtle hidden dependence on current-subsection tracking.
