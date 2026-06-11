# Research: sources/binutils-gdb/gas/testsuite/gas/arm/archv8m_1m-cmse-main.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8m_1m-cmse-main.s`
Purpose: positive counterpart for Armv8.1-M CMSE-main features. Important symbols/config: legal `clrm`, `vscclrm`, `vldr/vstr` with `FPSCR`, `VPR`, `P0`, `FPCXTNS/FPCXTS`, immediate/pre/post-index forms, mixed case, conditional forms. Dependencies: special register namespaces and new VFP/system transfer syntax. Integration role: acceptance corpus for recently added M-profile secure/VFP register features. Risks/study: mixed-case coverage is deliberate.
