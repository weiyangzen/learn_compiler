# Research: sources/binutils-gdb/gas/testsuite/gas/arc/extensions.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/extensions.s`
Purpose: user-defined extension namespace test. Important symbols/config: `.extCondCode`, `.extCoreRegister`, then use in `add.isbusy`, `add rwscreg,...`, etc. Dependencies: ARC extensibility pseudo-ops and integration into parser/register tables. Integration role: confirms custom condition codes and core registers become immediately usable in instructions. Risks/study: good compact example of extension metaprogramming in GAS.
