# Research: sources/binutils-gdb/opcodes/score-dis.c

Source group: `group-000576-c7ffd278b61e`
Grouped report: `Docs/researches/groups/group-000576-c7ffd278b61e_research.md`

## `sources/binutils-gdb/opcodes/score-dis.c`
- Purpose: Score architecture disassembler for Score3, with delegation to `s7_print_insn` for Score7. It decodes 16-, 32-, and 48-bit instruction encodings and prints them from a large template table.
- Important symbols: `score_opcodes[]` template table; `score_regname`/`regnames`; `print_insn_score16`, `print_insn_score32`, `print_insn_score48`; `s3_print_insn`; `score_get_arch`; `print_insn_big_score` and `print_insn_little_score`.
- Dependencies: BFD64-only build path, ELF Score headers, `disassemble_info`, and external `s7_print_insn`. The file embeds its own opcode table instead of referencing a separate generated structure.
- Integration role: it is both decoder and renderer for Score3. `s3_print_insn` determines instruction length via parity/layout bits, strips parity, and dispatches to the width-specific printer; the public `print_insn_*_score` functions select Score3 vs Score7 and endianness.
- Risks: many failure paths call `abort()` unless simulator-specific fallbacks are compiled in, so malformed bytes can be fatal in non-simulator builds; the instruction template mini-language is powerful but brittle; the file duplicates opcode-table data also visible in `score-opc.h`.
- Study notes: branch/immediate formatting is handwritten from bit slices in template escapes like `%b`, `%j`, `%m`, and `%bitstart-bitendr`. Understanding the parity stripping is key before reading the per-width printers.
