# Research: sources/binutils-gdb/gas/testsuite/gas/arm/float16-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/float16-bad.s`
Purpose: negative/edge `.float16` directive test. Important symbols/config: huge out-of-range values, `.float16_format alternative`, NaN/Inf spellings. Dependencies: half-precision literal parser, overflow handling, alternate-format rules. Integration role: ensures assembler diagnoses unsupported/overflow encodings. Risks/study: distinguishes IEEE vs alternative format semantics.
