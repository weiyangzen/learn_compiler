# Research: sources/binutils-gdb/gas/testsuite/gas/arc/asm-errors.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/asm-errors.s`
Purpose: negative general assembler diagnostics. Important symbols/config: illegal doubled suffix combinations like `adc.al.ra`, `adc.eq.eq`, and an absurdly overlong `add` operand list. Dependencies: suffix conflict detection and max-operand parsing. Integration role: catches parser robustness issues. Risks/study: small but high-signal for syntax-layer regressions.
