# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/t11_logs.s

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t11_logs.s`
Purpose: another H8/300SX disassembly corpus, this time for unary logical/shift/rotate instructions (`not`, `shll/shlr/shal/shar`, `rotl/rotr`, `rotxl/rotxr`). It covers register, memory, fixed-count immediates, variable-count register forms, and multiple operand widths.
Important symbols/configuration: `.h8300sx`, `_start`, and the per-line opcode comments. Dependencies/integration: paired with GDB’s H8 disassembler validation, stressing special encodings for shift counts like `#2/#4/#8/#16` and 5-bit immediates. Risks/study notes: several mnemonic families differ only by a nibble, so this file is good for spotting decoder aliasing bugs and sign/width mistakes in operand pretty-printing.
