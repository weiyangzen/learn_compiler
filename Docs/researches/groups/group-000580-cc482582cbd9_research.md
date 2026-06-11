## `sources/binutils-gdb/opcodes/tilegx-opc.c`
Purpose: this is the TILE-Gx opcode database and decoder core for the `opcodes` library. It defines the instruction catalog (`tilegx_opcodes`), operand catalog (`tilegx_operands`), pipeline-specific decode FSMs (`decode_X0_fsm`, `decode_X1_fsm`, `decode_Y0_fsm`, `decode_Y1_fsm`, `decode_Y2_fsm`), SPR/register name tables, and the runtime decoder entrypoint `parse_insn_tilegx()`.

Important symbols/configuration:
- `TREG_LR`, `TREG_SN`, `TREG_ZERO` encode architectural special registers used in opcode metadata.
- `DISASM_ONLY` gates out assembler-oriented data when built for kernel/libc consumers; in that mode the file uses `<asm/opcode-tile_64.h>` instead of `opcode/tilegx.h`.
- `tilegx_opcodes[336]` is the central opcode table. Each entry carries the mnemonic string, enum tag, operand count, per-pipeline operand index mapping, and, when `DISASM_ONLY` is off, bit masks/patterns used for encoding/matching.
- `BITFIELD()` and `CHILD()` implement a compact trie/FSM encoding. `find_opcode()` walks these flat tables until it lands on a terminal opcode enum.
- `tilegx_operands[35]` describes operand type, relocation kind, width, signedness/usage flags, shift/scaling metadata, and extractor/creator functions such as `get_Imm8_X0` and `create_SrcA_X1`.
- `tilegx_sprs[]`, `tilegx_num_sprs`, `get_tilegx_spr_name()` expose sorted SPR metadata for name lookup.
- `tilegx_register_names[]` is the canonical GPR/network/special register name table.

Dependencies and integration role:
- Depends on BFD relocation enums (`bfd.h`), target opcode/type declarations (`opcode/tilegx.h` or kernel header), and externally defined operand extractor/creator helpers.
- `tilegx_bundle_decoder_fsms[]` maps pipeline encoding IDs to the correct FSM, making this file the decode backend used by higher-level assembler/disassembler code.
- `parse_insn_tilegx()` is the bridge from raw 64-bit bundle bits to structured decoded instructions: it selects X-mode vs Y-mode pipes from `TILEGX_BUNDLE_MODE_MASK`, resolves the opcode per pipe, extracts operands, sign-extends signed fields, and converts PC-relative address operands into absolute bundle addresses.

Risks:
- The file is highly table-driven and opaque; correctness depends on tight synchronization between opcode enums, operand indices, FSM child offsets, relocation tags, and extractor functions. Small table drift would silently misdecode instructions.
- `get_tilegx_spr_name()` assumes `tilegx_sprs[]` stays numerically sorted because it uses `bsearch()`.
- In `parse_insn_tilegx()`, operand decoding uses `unsigned int opval`; signed address operands are sign-extended into that type and then adjusted with `pc`. That is fragile for negative PC-relative offsets on large 64-bit addresses because the arithmetic is visibly 32-bit-centered before the `pc` addition.

Study notes:
- Read this as generated data plus a tiny interpreter: the real logic is `find_opcode()` + `parse_insn_tilegx()`.
- The FSM layout is easier to follow if you treat each `BITFIELD(start,size)` entry as “extract these bits, then index the next `2^size` slots.”
- The visible opcode table already shows major ISA families: control flow, loads/stores, atomics, bitfield ops, scalar ALU, SIMD/vector ops, and system instructions.

## `sources/binutils-gdb/opcodes/tilepro-dis.c`
Purpose: this is the TILEPro bundle disassembler printer. It reads an 8-byte bundle from memory, decodes it with `parse_insn_tilepro()`, suppresses padding nops/fnops, formats operands, and emits a bundle-style textual form like `{ insn ; insn ... }`.

Important symbols/configuration:
- `contains_insn()` is a local helper that decodes a bundle at a given address and searches for a specific mnemonic plus optional first/second operand matches; on success it returns the matched instruction’s last operand through `last_operand_ret`.
- `print_insn_tilepro()` is the public disassembler hook. It sets `disassemble_info` layout fields (`bytes_per_line`, `bytes_per_chunk`, `display_endian`) and prints each decoded instruction.
- `TREG_ZERO` is used in immediate reconstruction heuristics.
- Operand formatting branches on `tilepro_operand->type`:
  - registers use `tilepro_register_names[num]`
  - SPRs use `get_tilepro_spr_name(num)` with numeric fallback
  - immediates print numerically, with optional reconstructed-address comments
  - addresses go through `info->print_address_func`

Dependencies and integration role:
- Depends on `bfd.h`, ELF TILEPro headers, `disassemble.h`, and opcode-layer TILEPro decode/types from `opcode/tilepro.h`.
- It is a consumer of the opcode database/decoder, not a source of decode truth itself.
- The immediate-comment heuristic integrates across adjacent bundles: `ADDLI` looks back for `AULI`, and `AULI` looks back for `MOVELI`, to annotate synthesized addresses.

Risks:
- Address reconstruction is intentionally heuristic and local: it only looks one bundle back, requires specific mnemonic/operand patterns, and ignores longer or reordered construction sequences, so comments can be incomplete.
- `contains_insn()` silently returns “not found” on memory-read failure; that is fine for commentary but can hide why an annotation disappeared.
- `memaddr - TILEPRO_BUNDLE_SIZE_IN_BYTES` can underflow for the first bundle in a region; the failure path is harmless but still relies on callback behavior.
- Register operand printing indexes `tilepro_register_names[num]` directly, so malformed decode data would surface as out-of-bounds access.

Study notes:
- The padding suppression logic is subtle: default skip mnemonic is `FNOP`, but if any instruction in the bundle cannot bundle, it switches to skipping `NOP` instead.
- `contains_insn()` is a useful pattern for post-decode bundle inspection without reimplementing decode logic.
- This file is printer-focused; if behavior looks wrong, the likely causes are upstream decode tables or the address-construction heuristic rather than formatting itself.
