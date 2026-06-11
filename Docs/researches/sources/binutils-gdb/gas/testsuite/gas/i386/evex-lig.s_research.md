# Research: sources/binutils-gdb/gas/testsuite/gas/i386/evex-lig.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/evex-lig.s`
- Purpose: exhaustive positive parser/encoder coverage for EVEX `LIG` scalar FP/int conversion instructions in GAS i386 mode, including AT&T and Intel syntax in one file.
- Important symbols/config: `_start`; mid-file `.intel_syntax noprefix`; extensive use of `{k7}` masking, `{z}` zeroing, `{sae}` and `{rn/ru/rd/rz-sae}` rounding controls, EVEX FP16 forms near the end, and displacement edge cases labeled `Disp8`.
- Dependencies/integration: exercises GAS EVEX operand parsing, opcode tables, compressed-disp8 scaling, masking/rounding grammar, alias mnemonics (`vcmpeqsd` vs named predicate forms), and dual-syntax support. It is a high-volume regression input for the assembler testsuite.
- Risks/study notes: coverage is breadth-heavy but hard to audit manually; duplicated pattern blocks can hide omissions or copy/paste errors. Good file to study EVEX scalar syntax families, especially compare predicates and disp8 boundary behavior.
