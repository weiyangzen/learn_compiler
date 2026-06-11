# Research: sources/binutils-gdb/gas/testsuite/gas/arm/blx-local.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/blx-local.s`
Purpose: ARM-side local interworking branch/call test. Important symbols/config: `.arch armv5t`, ARM `one` calling Thumb/ARM locals and undefineds, Thumb function `foo`, ARM `foo2` with conditional branches to Thumb symbol. Dependencies: interworking relocations, `.thumb_func`, and objdump formatting. Integration role: strong ARM-side counterpart to previous file. Risks/study: file header requests detailed objdump output, showing binary inspection is intended.
