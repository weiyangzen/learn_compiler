# Research: sources/binutils-gdb/opcodes/ft32-dis.c

Source group: `group-000546-676c6e3fdfef`
Grouped report: `Docs/researches/groups/group-000546-676c6e3fdfef_research.md`

## `sources/binutils-gdb/opcodes/ft32-dis.c`

Purpose: FT32 disassembler implementation. It reads one 32-bit instruction, optionally expands “shortcode” dual-ops, and prints assembly text using the opcode metadata table.

Important symbols/configuration:
- `sign_extend(int bit, int value)` performs manual sign extension from a named sign bit.
- `ft32_opcode1` is the main decoder/printer for one logical instruction word:
  - linearly searches `ft32_opc_info` for `(iword & mask) == bits`,
  - prints mnemonic and optional width suffix from `dw`,
  - walks a bitmask of abstract fields (`oo->fields`) and prints operands field-by-field.
- Special operand decoding cases include:
  - `FT32_FLD_CBCRCV`: condition-code decoding into textual predicates (`nz`, `z`, `ae`, etc.),
  - `FT32_FLD_RIMM`: either register or signed immediate depending on bit `0x400`,
  - `FT32_FLD_PA` / `FT32_FLD_AA`: absolute/partial addresses printed via `info->print_address_func`.
- `ft32_opcode` handles bundled shortcodes by calling `ft32_decode_shortcode` and printing two sub-ops separated by `"; "`.
- `print_insn_ft32` is the disassembler entry point: read 4 bytes, emit raw hex word, disassemble, return fixed length `4`.

Dependencies:
- Opcode metadata/types/macros from `opcode/ft32.h` and `ft32_opc_info`.
- Standard binutils disassembler interface via `disassemble_info`, `read_memory_func`, `memory_error_func`, `fprintf_func`, `bfd_getl32`.

Integration role:
- This is the FT32 target hook used by generic disassembly frontends. It is table-driven and intentionally keeps ISA-specific formatting out of the generic layer.

Risks:
- Instruction lookup is linear over `ft32_opc_info`; acceptable for small tables, but not scalable.
- `sign_extend` uses `1 << bit` on `int`; safe for the current bit sizes shown, but brittle if reused for wider fields.
- Output formatting is tightly coupled to field-bit constants and special-case condition decoding; table/schema changes require printer updates.
- `addr` is marked unused in `ft32_opcode` but is cast back for shortcode decode, so the signature is semantically relevant.

Study notes:
- Start with `ft32_opc_info` to understand what `fields`, `mask`, and `bits` mean; then read `ft32_opcode1`.
- The field loop uses `lobit = f & -f`, so field constants are intended as bit flags, not ordinal enums.
