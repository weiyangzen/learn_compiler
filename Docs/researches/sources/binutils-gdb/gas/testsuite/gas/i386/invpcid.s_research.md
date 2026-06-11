# Research: sources/binutils-gdb/gas/testsuite/gas/i386/invpcid.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/invpcid.s`
Purpose: positive `invpcid` test with repetition and mode/syntax changes. Important symbols/config: `.rept 2`, AT&T/Intel syntax, temporary `.code16` inside loop; integration role: checks stable parsing/encoding across repeated state transitions; risks/study notes: odd structure suggests the testsuite also cares about disassembly/listing consistency after syntax/mode flips.
