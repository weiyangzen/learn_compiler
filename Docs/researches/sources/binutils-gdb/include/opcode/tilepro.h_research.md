# Research: sources/binutils-gdb/include/opcode/tilepro.h

Source group: `group-000490-e6c7e08e5ed8`
Grouped report: `Docs/researches/groups/group-000490-e6c7e08e5ed8_research.md`

## `sources/binutils-gdb/include/opcode/tilepro.h`
- Purpose: TILEPro counterpart to `tilegx.h`, with bundle opcode metadata plus extra support for the architecture’s static-network (“SN”) instruction subset.
- Important symbols: `tilepro_mnemonic`, `tilepro_pipeline`, `struct tilepro_operand`, `struct tilepro_opcode`, `struct tilepro_decoded_instruction`, and, when `DISASM_ONLY` is not set, `tilepro_sn_mnemonic`, `tilepro_sn_opcode`, `tilepro_sn_route_encode`, and `tilepro_sn_route_decode`.
- Dependencies: external tables/functions include `tilepro_operands`, `tilepro_bundle_decoder_fsms`, `tilepro_opcodes`, `parse_insn_tilepro`, and `find_opcode`; non-kernel/non-libc builds also expose register and SPR name tables. SN-specific tables disappear under `DISASM_ONLY`.
- Integration role: similar to TILE-Gx, but with two encoding families in one header: normal bundled instructions and 16-bit static-network instructions. `TILEPRO_BUNDLE_Y_ENCODING_MASK` selects bundle encoding shape, while the SN helpers and enums support a separate compact instruction path.
- Risks: preprocessor conditionals materially change the public surface, so compilation mode affects available metadata. The many `_SN` mnemonic variants double maintenance burden and raise alias/duplication risk. As with TILE-Gx, bitfield helpers depend on exact positional correctness and can fail silently if paired with wrong opcode metadata.
- Study notes: the SN path is the distinctive piece here. Normal bundle decode uses five pipelines like TILE-Gx; SN decode adds its own operand count limits, route encode/decode tables, and opcode descriptors, so consumers must know which instruction stream they are interpreting.
