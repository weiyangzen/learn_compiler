# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t04_sub.s

Source group: `group-000225-832078e9c651`
Grouped report: `Docs/researches/groups/group-000225-832078e9c651_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t04_sub.s`
- Purpose: exhaustive H8/300SX GAS encoding fixture for `sub` across `.b`, `.w`, and `.l`. Each instruction line is paired with the expected machine-code bytes in comments, so the file acts as a golden source for assembler output verification.
- Important symbols/configuration: `.h8300sx` selects the ISA variant under test; `_start` is the only code label; `.text` and `.end` frame a standalone assembly unit. Operand syntax deliberately exercises immediate widths (`:3`, `:8`, `:16`, `:32`), absolute addresses, register classes (`r?h`, `r?`, `er?`), indexed operands (`r2l.b`, `r2.w`, `er2.l`), and auto-inc/dec forms.
- Dependencies: depends on GAS understanding H8/300SX-specific addressing syntax and operand-size suffixes. The expected hex comments implicitly depend on the testsuite comparing emitted bytes against these encodings.
- Integration role: this is a coverage-heavy regression asset for subtraction encoding, especially multi-operand memory forms and less common indexed/displacement encodings that are easy to break in parser or encoder changes.
- Risks: the file is manually enumerated and very repetitive, so silent copy/paste mistakes in either operands or expected hex are plausible. It is also almost entirely positive coverage; there are no visible invalid-form tests or behavioral checks beyond encoding.
- Study notes: read it as a matrix. The early blocks establish immediate/register/memory patterns, then the file expands systematically into memory-to-memory combinations, and finally repeats the same structure for word and long widths. The opcode comment deltas are useful for spotting which bits encode size, addressing mode, and index-register class.
