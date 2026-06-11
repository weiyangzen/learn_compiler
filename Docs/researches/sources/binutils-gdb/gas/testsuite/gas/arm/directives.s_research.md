# Research: sources/binutils-gdb/gas/testsuite/gas/arm/directives.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/directives.s`
Purpose: same-line ARM-specific directive parsing test. Important symbols/config: `.cpu`, `.arch`, `.arch_extension`, `.syntax`, `.thumb`, `.code`, `.req/.unreq`, and `.eabi_attribute` separated by semicolons. Dependencies: directive parser, statement separator handling, register aliases. Integration role: ensures multiple directives and instructions can coexist on one line. Risks/study: syntax robustness is the whole point.
