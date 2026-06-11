# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-segment.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-segment.s`
Purpose: positive coverage for legal segment-register moves in 64-bit mode. Important items: memory forms with `movw/mov`, reg transfers to/from `%ds`, and cases that avoid or require REX using `%rax/%r8`. Integration role: segment-move encoding, including REX interaction. Risks/study notes: compare with `x86-64-inval-seg.s` to isolate the legal size subset.
