# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_13.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_13.s`
Purpose: invalid case where the prefixed register is reused as an input operand in the consumer. The label `bar:` proves a local label between prefix and consumer does not break sequence tracking; the error is semantic, not control-flow related. Study note: MOVPRFX consumer may destructively use the destination, but not arbitrarily read it as a normal source.
