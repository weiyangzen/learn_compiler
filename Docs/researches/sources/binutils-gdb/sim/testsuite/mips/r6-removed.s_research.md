# Research: sources/binutils-gdb/sim/testsuite/mips/r6-removed.s

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/r6-removed.s`
- Purpose/config: negative test ensuring R6-removed instructions are rejected and trigger the reserved-instruction trap text. It should never reach `fail` if `removed_instr` expands correctly.
- Key symbols/deps/integration/risks: depends on `r6-removed.inc`, which is not shown here, so the concrete opcode coverage is outside this prompt. Integration role is assembler/simulator invalid-instruction enforcement; main study note is that this file is only the harness wrapper around the included instruction list.
