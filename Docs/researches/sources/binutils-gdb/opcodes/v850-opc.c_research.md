# Research: sources/binutils-gdb/opcodes/v850-opc.c

Source group: `group-000582-e3963a016aba`
Grouped report: `Docs/researches/groups/group-000582-e3963a016aba_research.md`

## `sources/binutils-gdb/opcodes/v850-opc.c`
- Purpose: central V850 opcode/operand definition file for libopcodes; it encodes operand bit layouts, validation/packing helpers, and the large `v850_opcodes[]` instruction table used by assembler/disassembler paths.
- Important symbols: `OP/BOP/BOP7/one/two` build opcode words; many `insert_*`/`extract_*` helpers implement split-field immediates, displacements, register encodings, bitfield operands, vectors, cache/prefetch ops, and SR/SelID packing; `v850_msg_is_out_of_range` classifies selected diagnostics; `v850_operands[]` maps operand IDs to width/shift/handlers/flags/relocs.
- Dependencies/config: tightly coupled to `opcode/v850.h` flag definitions, BFD relocation constants, and `gas/config/tc-v850.c` per comments; operand table order matters for assembler relaxation and alias handling, especially `D9_RELAX` immediately before `D22`.
- Integration role, risks, study notes: `v850_opcodes[]` is both disassembler match data and assembler overload-resolution data, so table order is ABI-like behavior; `G_pos` makes `POS`/`WIDTH` stateful and order-dependent; many helpers depend on alignment/sign-extension corner cases, and pointer-identity checks in `v850_msg_is_out_of_range` mean error strings must stay canonical.
