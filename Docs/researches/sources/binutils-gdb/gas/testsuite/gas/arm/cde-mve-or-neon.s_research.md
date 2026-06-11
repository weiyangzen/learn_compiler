# Research: sources/binutils-gdb/gas/testsuite/gas/arm/cde-mve-or-neon.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/cde-mve-or-neon.s`
Purpose: CDE vector/coproc instruction coverage for S/D register forms shared with MVE/Neon contexts. Important symbols/config: `vcx1/2/3` and accumulator variants on `p0..p7`, `s/d` regs, many immediate ranges. Dependencies: CDE extension parser, coprocessor numbering, and scalar/vector register forms. Integration role: acceptance corpus for shared-format CDE ops. Risks/study: immediate values chosen to light up distinct bitfields.
