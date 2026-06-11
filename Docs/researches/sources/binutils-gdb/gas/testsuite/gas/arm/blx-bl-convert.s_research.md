# Research: sources/binutils-gdb/gas/testsuite/gas/arm/blx-bl-convert.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/blx-bl-convert.s`
Purpose: call-conversion test between `blx` and `bl` when target state known. Important symbols/config: Thumb `entry` does `blx label` to Thumb symbol; ARM `label2` does `blx label3` to ARM symbol. Dependencies: relocation selection and assembler optimization/conversion based on symbol state. Integration role: ensures unnecessary state-switch calls can be canonicalized. Risks/study: function annotations are essential.
