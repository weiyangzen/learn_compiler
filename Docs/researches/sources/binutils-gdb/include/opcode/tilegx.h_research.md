# Research: sources/binutils-gdb/include/opcode/tilegx.h

Source group: `group-000490-e6c7e08e5ed8`
Grouped report: `Docs/researches/groups/group-000490-e6c7e08e5ed8_research.md`

## `sources/binutils-gdb/include/opcode/tilegx.h`
- Purpose: public opcode/bit-encoding description for TILE-Gx bundles. It provides mnemonic IDs, operand metadata, opcode metadata, pipeline compatibility, and a large set of inline extract/create helpers for bundle bitfields.
- Important symbols: `tilegx_bundle_bits`, `tilegx_mnemonic`, `tilegx_pipeline`, `tilegx_operand_type`, `struct tilegx_operand`, `struct tilegx_opcode`, and `struct tilegx_decoded_instruction`. `TILEGX_BUNDLE_MODE_MASK` and the `TILEGX_*_BUNDLE_*` constants encode bundling layout assumptions.
- Dependencies: self-contained in this snippet except for external tables/functions declared here: `tilegx_operands`, `tilegx_bundle_decoder_fsms`, `tilegx_opcodes`, and `parse_insn_tilegx`. Non-kernel/non-libc builds additionally expose register and SPR name tables.
- Integration role: the inline `get_*`/`create_*` helpers are low-level encoding primitives used by assemblers/disassemblers and likely by generated decode tables. `pipes` in `struct tilegx_opcode` constrains which of X0/X1/Y0/Y1/Y2 slots can carry an instruction.
- Risks: field helpers aggressively cast to `unsigned int`, so callers must already know which fields live in lower vs upper 32 bits. The API assumes exact bundle layout and bit numbering; any mismatch in generated opcode tables or FSMs would silently misdecode. `sign_extend()` is generic but width-sensitive and easy to misuse.
- Study notes: TILE-Gx is bundle-centric, not single-instruction-centric. Read this header as three layers: bundle field extractors/creators, operand descriptors that bind those helpers to semantic operand kinds, and opcode descriptors that bind mnemonic + pipe legality + operand sequence.
