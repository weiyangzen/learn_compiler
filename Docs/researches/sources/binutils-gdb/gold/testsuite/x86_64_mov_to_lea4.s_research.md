# Research: sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea4.s

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea4.s`
- Purpose: variant of case 1 with `foo` explicitly hidden.
- Important symbols/configuration: `.globl foo`, `.hidden foo`, local body, `_start` with two `movq foo@GOTPCREL` loads.
- Dependencies: ELF symbol visibility handling in assembler and linker.
- Integration role: exercises a common relaxation-enabling condition: non-preemptible hidden symbol references.
- Risks: test value depends on gold’s interpretation of visibility during relaxation.
- Study notes: compare with cases 1 and 3 to separate “global but hidden” from “global default” and “local”.
