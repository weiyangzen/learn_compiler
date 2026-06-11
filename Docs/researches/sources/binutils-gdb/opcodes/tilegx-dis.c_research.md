# Research: sources/binutils-gdb/opcodes/tilegx-dis.c

Source group: `group-000579-3044d95c2a84`
Grouped report: `Docs/researches/groups/group-000579-3044d95c2a84_research.md`

## `sources/binutils-gdb/opcodes/tilegx-dis.c`
- Purpose: TILE-Gx disassembler entrypoint that decodes one instruction bundle and prints it in bundle syntax.
- Important symbols/configuration:
  - `print_insn_tilegx`: only function in the file.
  - Local `decoded[TILEGX_MAX_INSTRUCTIONS_PER_BUNDLE]` stores per-slot decode results.
  - `parse_insn_tilegx(bfd_getl64(opbuf), memaddr, decoded)` performs bundle decode.
  - `padding_mnemonic` chooses whether padding to suppress is `TILEGX_OPC_FNOP` or `TILEGX_OPC_NOP`.
  - Output format is `{ insn ; insn ; ... }`.
- Dependencies:
  - `opcode/tilegx.h` supplies decode structures, mnemonic enums, operand metadata, register names, `parse_insn_tilegx`, and `get_tilegx_spr_name`.
  - `bfd.h`, `elf/tilegx.h`, `elf-bfd.h`, `disassemble.h` provide BFD/disassembly integration.
  - Uses `bfd_getl64`, so bundle extraction is explicitly little-endian.
- Integration role:
  - Architecture-specific libopcodes formatter for a fixed-size TILE-Gx bundle.
  - Sets disassembler presentation parameters (`bytes_per_line`, `bytes_per_chunk`, `display_endian`) and converts decoded operands into register, SPR, immediate, or address text.
  - Suppresses padding nops/fnops to keep bundle output compact, except when an all-padding bundle would otherwise print nothing.
- Risks:
  - Hardcodes little-endian display and bundle interpretation.
  - `abort()` on unknown operand type instead of producing fallback text.
  - Padding suppression intentionally hides some encoded no-ops, which is cleaner for humans but loses exact slot visibility.
  - Invalid opcode names fall back to `"<invalid>"`, but decode still depends on external parser correctness.
- Study notes:
  - The file is a thin formatting layer; most architectural knowledge lives in `parse_insn_tilegx` and operand/opcode tables outside this file.
  - The most notable policy choice is padding suppression: unbundleable instructions switch the skipped filler from `fnop` to `nop`, matching bundle semantics described in comments.
