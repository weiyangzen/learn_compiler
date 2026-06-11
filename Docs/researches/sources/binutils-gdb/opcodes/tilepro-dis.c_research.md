# Research: sources/binutils-gdb/opcodes/tilepro-dis.c

Source group: `group-000580-cc482582cbd9`
Grouped report: `Docs/researches/groups/group-000580-cc482582cbd9_research.md`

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
