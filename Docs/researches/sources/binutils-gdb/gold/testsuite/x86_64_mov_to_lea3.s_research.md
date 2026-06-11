# Research: sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea3.s

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea3.s`
- Purpose: variant of case 1 where `foo` is not declared `.globl`.
- Important symbols/configuration: local `foo` function, global `_start`, same pair of `movq foo@GOTPCREL(%rip), ...` instructions.
- Dependencies: same assembler/linker GOTPCREL machinery as case 1.
- Integration role: isolates how symbol binding affects relaxation eligibility.
- Risks: none beyond the usual text-output coupling in the harness.
- Study notes: direct local-vs-global comparison against `x86_64_mov_to_lea1.s`.
