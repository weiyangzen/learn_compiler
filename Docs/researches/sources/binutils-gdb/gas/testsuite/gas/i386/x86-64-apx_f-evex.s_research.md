# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx_f-evex.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx_f-evex.s`
- Purpose: exhaustive positive test for 64-bit APX_F-capable instructions forced through the `{evex}` pseudo-prefix; `_start` enumerates arithmetic, logic, shifts/rotates, BMI/BMI2, KMOV, system, MOVDIR, WRSS/U, and compare-exchange-add forms across byte/word/dword/qword widths.
- Dependencies/integration: depends on GAS EVEX/APX_F parsing, register-width selection, memory addressing, and opcode promotion rules; biggest risks are table drift and false confidence because this file is all acceptance coverage, with dense repetition useful for studying operand-form coverage patterns.
