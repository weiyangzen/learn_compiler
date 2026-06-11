# Research: sources/binutils-gdb/gas/testsuite/gas/arc/fpu.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/fpu.s`
Purpose: ARC FPU disassembly coverage where encodings overlap FPX. Important symbols/config: scalar conversion, compare, arithmetic, sqrt mnemonics. Dependencies: FPU extension opcode decode/printer selection. Integration role: prevents ambiguity regressions in disassembler naming. Risks/study: comment explains overlap rationale; source is primarily for objdump expectations.
