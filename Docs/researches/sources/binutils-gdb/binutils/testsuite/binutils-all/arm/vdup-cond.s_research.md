# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/arm/vdup-cond.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/arm/vdup-cond.s`
Purpose: ARM-mode testcase for conditional NEON `vdup` mnemonics under all condition codes plus unconditional form. It exercises parser and printer coverage for condition suffixes.

Important symbols/configuration: `.arm`, executable section `.vdups`, fifteen `vdup*.32 d0, r0` forms. This is systematic ISA syntax coverage.

Integration role: validates condition-code parsing/encoding and disassembly rendering for NEON duplication instructions in ARM state. It complements Thumb-specific coverage elsewhere.

Risks/study notes: highly regular file; failures usually mean opcode table or suffix handling issues.
