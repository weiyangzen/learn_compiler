# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/t06_ari2.s

Source group: `group-000381-c428cab5f76c`
Grouped report: `Docs/researches/groups/group-000381-c428cab5f76c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t06_ari2.s`

This file is a compact H8/300SX arithmetic-extension test matrix for “arith_2”. It covers `addx`, `subx`, increment/decrement families, decimal adjust (`daa`, `das`), and multiply/divide instructions across signed/unsigned variants and widths. As in the other tests, the right-hand comments are expected machine encodings.

Important symbols/configuration:
- `_start` is the only exported label; `.h8300sx` selects the ISA.
- `addx`/`subx` are tested in `.b`, `.w`, `.l` forms with immediate, register, memory, and selected memory-to-memory patterns.
- `inc`/`dec` and `adds.l`/`subs.l` cover small literal step sizes (`#1`, `#2`, `#4` where applicable).
- Multiply/divide coverage includes `mulxu`, `divxu`, `mulxs`, `divxs`, plus `mulu`, `mulu/u`, `muls`, `muls/u`, `divu`, `divs`.
- Operand-size distinctions are visible in mnemonic suffixes and in whether operands use `rN` or `erN`.

Dependencies/integration role:
- Depends on GAS H8/300SX support and the disassembler testsuite comparing decoded text to the intended forms.
- Acts as a focused regression target for arithmetic mnemonics that are less common than plain `add`/`sub`, especially those with signedness or extended-width naming differences.

Risks:
- Several mnemonics differ only by one character (`mulxu` vs `mulxs`, `mulu` vs `mulu/u`), so disassembler spelling regressions are easy to miss without this file.
- Coverage is intentionally selective for addressing modes; unlike `t05_cmp.s`, it is not a full cross-product for every arithmetic instruction.
- The unusual `/u` spellings are ABI/tooling sensitive because printers and parsers must agree exactly.

Study notes:
- This file is best read as opcode-family coverage rather than addressing-mode coverage.
- `addx`/`subx` show how the same family scales from byte to long word with different prefixes.
- The multiply/divide block is a good reference for signedness naming conventions accepted by the assembler on H8/300SX.
