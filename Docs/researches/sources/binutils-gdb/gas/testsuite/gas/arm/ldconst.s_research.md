# Research: sources/binutils-gdb/gas/testsuite/gas/arm/ldconst.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldconst.s`
Purpose: `ldr reg, =expr` literal-pool pseudo coverage. Important symbols/config: constants across modified-immediate/literal-pool boundaries, conditionals, macros loading `=ext_symbol` and `=ext_symbol + 0x1000`, explicit `.pool`. Dependencies: literal-pool manager and constant-materialization heuristics. Integration role: high-value pseudo-op regression. Risks/study: macro at end exercises symbol literals in several regs.
