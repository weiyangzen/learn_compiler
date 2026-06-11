# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval.s`
Purpose: general negative i386 assembly corpus mixing illegal addressing, suffixes, register sizes, segment ops, bad Intel forms, and malformed instruction names. Important symbols/config: `.allow_index_reg`, syntax switch to Intel and back; integration role: broad semantic/parser rejection suite; risks/study notes: highly heterogeneous, so use it as a diagnostic regression bucket rather than as a single themed test.
