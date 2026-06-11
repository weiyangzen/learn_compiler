# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/build-attributes/ba-1.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/build-attributes/ba-1.s`
Positive test for `.aeabi_subsection` and `.aeabi_attribute`, covering integer and string encodings, subsection switching, symbolic constants, expression evaluation, and feature-bit tags (`BTI`, `GCS`, `PAC`). It depends on attribute-section machinery rather than instruction encoding and is important for object metadata generation; risk lies in subtle statefulness across subsection switches.
