# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/opc-i.pl

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/opc-i.pl`
Purpose: generator for IA-64 I-unit/integer-special opcode coverage, mixing packed integer ops, bitfield ops, moves to special registers, bit-test predicates, and hinted `mov` forms to branch registers. Important symbols/config: heredoc emits the fixed prologue/body; `@ctype`, `@mwh`, and `@ih` expand `tbit*`, `tnat*`, and `mov(.ret)(.sptk/.dptk)(.imp)` combinations; comments document deliberate warning avoidance for `mov pr.rot`. Integration role: emits `opc-i.s`. Risks/study notes: includes template-forcing padding NOPs and warning-suppression comments, so generated form is partly assembler-behavior-dependent rather than purely ISA-driven.
