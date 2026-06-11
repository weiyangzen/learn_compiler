# Research: sources/binutils-gdb/gas/testsuite/gas/tic4x/registers.s

Source group: `group-000268-4dce90338875`
Grouped report: `Docs/researches/groups/group-000268-4dce90338875_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic4x/registers.s`
Purpose: verifies that the assembler accepts the expected TIC3x/TIC4x register names and aliases.

Important symbols/configuration:
- Uses `.ifdef TEST_ALL`, `TEST_C3X`, and `TEST_C4X` to split common vs architecture-specific register coverage.
- `start` anchors the first instruction sequence.
- Base-name coverage includes `R0`-`R7`, `AR0`-`AR7`, `DP`, `IR0`, `IR1`, `BK`, `SP`, `ST`, plus `IE/IF/IOF` for C3x and `DIE/IIE/IIF`, `R8`-`R11`, `IVTP`, `TVTP` for C4x.
- Alternative-name coverage uses `F0`-`F11` via `ldf`, confirming float-register aliases for the general `R*` bank.

Dependencies:
- Depends on TIC4x register tables in GAS and on instructions `ldi`, `ldf`, and `ldpe` being valid carriers for those register operands.

Integration role:
- Acts as a targeted name-resolution regression test separate from the much larger opcode matrix.

Risks:
- It checks acceptance, not semantic distinctness; aliasing bugs could still pass if two names assemble identically when they should not.
- Coverage is limited to visible names used here; no invalid-name diagnostics are exercised.

Study notes:
- This file is best read as a register namespace checklist.
- The split between `ldi` and `ldf` shows the assembler must accept both canonical and alternate floating-point spellings.
