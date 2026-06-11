# Research: sources/binutils-gdb/gas/testsuite/gas/arc/asm-errors-3.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/asm-errors-3.s`
Purpose: negative syntax/slotting test under `.cpu ARCHS`. Important symbols/config: delayed branches `bl.d`, memory ops after delay slots, branch forms using `@foo` and local labels, `ei_s 1`. Dependencies: ARC delay-slot rules, operand parsing, and architecture legality checks. Integration role: exercises multi-instruction diagnostic paths, not just one-line syntax errors. Risks/study: sequence matters; several lines likely test forbidden delay-slot occupants.
