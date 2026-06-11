# Research: sources/binutils-gdb/gas/testsuite/gas/arc/asm-errors-2.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/asm-errors-2.s`
Purpose: minimal negative parser test. Important symbols/config: `dsp_fp_cmp r0` with missing operands. Dependencies: ARC mnemonic arity validation. Integration role: ensures assembler emits an argument-count diagnostic for extension opcode syntax. Risks/study: no inline `dg-error`, so expectation lives in companion `.l`/stderr baseline outside prompt.
