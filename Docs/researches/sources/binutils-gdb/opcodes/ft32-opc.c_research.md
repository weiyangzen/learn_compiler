# Research: sources/binutils-gdb/opcodes/ft32-opc.c

Source group: `group-000546-676c6e3fdfef`
Grouped report: `Docs/researches/groups/group-000546-676c6e3fdfef_research.md`

## `sources/binutils-gdb/opcodes/ft32-opc.c`

Purpose: static FT32 opcode metadata table. It defines the mnemonic set, decode masks, fixed bit patterns, suffix behavior, and operand-field composition consumed by the disassembler (and likely assembler-side logic elsewhere).

Important symbols/configuration:
- `const ft32_opc_info_t ft32_opc_info[]` is the sole payload.
- Each entry encodes:
  - mnemonic string,
  - `dw` flag controlling `.b/.s/.l` suffix printing,
  - `mask` and `bits` for recognition,
  - `fields` bitmask describing operand extraction/format order.
- Examples:
  - simple fixed forms: `nop`, `return`, `reti`, `halt`;
  - ALU/register-immediate family reusing `FT32_FLD_R_D|FT32_FLD_R_1|FT32_FLD_RIMM`;
  - control-flow forms using `FT32_FLD_PA`, `FT32_FLD_CBCRCV`, `FT32_FLD_CR`, `FT32_FLD_R_2`.
- The sentinel `{ NULL, 0, 0, 0, 0 }` terminates table scans.

Dependencies:
- Entirely dependent on `opcode/ft32.h` for `ft32_opc_info_t` and all `FT32_FLD_*` layout constants.

Integration role:
- Serves as the authoritative decode specification for FT32. `ft32-dis.c` linearly matches against this table and prints operands according to its `fields`.

Risks:
- Entry order matters because decode stops at the first matching row; more-specific masks must appear before broader aliases.
- No comments explain precedence or overlapping encodings, so regressions are easy if entries are reordered.
- The table mixes architectural instructions and built-in helper/memory ops (`memcpy`, `strlen`, `streamin/out`), which may deserve extra scrutiny during ISA changes.

Study notes:
- Read the table as declarative decode rules rather than executable logic.
- When investigating a printed operand sequence, map the `fields` bitmask back to the switch cases in `ft32_opcode1`.
