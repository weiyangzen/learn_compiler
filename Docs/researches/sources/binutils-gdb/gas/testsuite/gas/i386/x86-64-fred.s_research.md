# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fred.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fred.s`
Purpose: minimal acceptance test for FRED instructions in 64-bit mode.

Important symbols/configuration: `.text`, `_start`, two instructions in AT&T-ish mode and repeated after `.intel_syntax noprefix`: `erets` and `eretu`.

Dependencies: depends on GAS recognizing the new FRED mnemonics independent of syntax mode.

Integration role: smoke test for parser support of newly added architectural instructions.

Risks: extremely narrow. It checks mnemonic acceptance only; no operand, prefix, or mode-error coverage is present.

Study notes: because these are operandless instructions, this file mostly guards keyword-table and opcode mapping correctness.
