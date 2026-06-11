# Research: sources/binutils-gdb/include/opcode/pdp11.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/pdp11.h`
- Compact schema header for PDP-11 opcode tables and instruction-set extension tagging.
- Important symbols: opcode operand-shape constants (`PDP11_OPCODE_*`), extension IDs (`PDP11_BASIC`, `PDP11_EIS`, `PDP11_FPP`, etc.), `struct pdp11_opcode`, and extern tables `pdp11_opcodes[]`, `pdp11_aliases[]`.
- Integration role: separates syntax shape (`type`) from architectural availability (`extension`), letting assembler/disassembler choose valid mnemonics for a configured PDP-11 subset.
- Dependencies: none explicit; concrete tables live elsewhere.
- Risks: `extension` values are plain small integers used as array indices per comment, so ABI stability matters; operand `type` is coarse and requires external logic for actual addressing-mode parsing.
- Study notes: this header is mostly taxonomy. The interesting part is the explicit distinction between canonical opcodes and aliases.
