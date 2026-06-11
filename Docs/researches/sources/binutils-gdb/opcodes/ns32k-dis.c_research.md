# Research: sources/binutils-gdb/opcodes/ns32k-dis.c

Source group: `group-000571-f6d3713cca41`
Grouped report: `Docs/researches/groups/group-000571-f6d3713cca41_research.md`

## `sources/binutils-gdb/opcodes/ns32k-dis.c`
- Purpose: Disassembler for National Semiconductor 32000-family instructions, including operand decoding for the architecture’s dense bit-packed formats and rich addressing modes.
- Important symbols/configuration:
  - `struct private` caches fetched instruction bytes and provides `OPCODES_SIGSETJMP` bailout state.
  - `FETCH_DATA` and `fetch_data` lazily read more bytes through `read_memory_func`; decode errors longjmp out instead of deeply propagating status.
  - Bit/field utilities: `bit_extract`, `bit_extract_simple`, `bit_copy`, `sign_extend`, `flip_bytes`, `get_displacement`.
  - Operand option tables (`opt_u`, `opt_U`, `opt_O`, `opt_C`, `opt_S`, register-name lists) support human-readable rendering of bitmask operands and special registers.
  - `print_insn_arg` is the main operand formatter; `print_insn_ns32k` finds an opcode in `ns32k_opcodes[]`, then decodes operands according to that entry’s operand descriptor string.
- Dependencies:
  - External opcode metadata from `opcode/ns32k.h` (`ns32k_opcodes`, operand formats, `MAX_ARGS`, `ARG_LEN`).
  - BFD disassembler callbacks (`read_memory_func`, `memory_error_func`, `print_address_func`).
  - i18n macros from `opintl.h`.
- Integration role:
  - Converts instruction bytes into assembly text for libopcodes consumers.
  - Handles PC-relative operands specially by embedding sentinel `NEXT_IS_ADDR` markers in temporary strings, then later routing them through `print_address_func`.
- Risks:
  - Uses global `static disassemble_info *dis_info`, so the decoder is not reentrant/thread-safe.
  - `sprintf`/`strcat` into fixed operand buffers rely on external size guarantees from `ARG_LEN`; malformed or unexpected formats could stress bounds.
  - `list_search (Ivalue, 0 ? list_M032 : list_M532, ...)` and similarly for `P` visibly hard-code one register-name table, so CPU-variant selection is absent in this subset.
  - Float rendering assumes host IEEE formats after byte-flipping; invalid encodings are detected, but host-format dependence remains.
- Study notes:
  - Addressing-mode decoding is concentrated in the `'F'/'L'/'B'/'W'/'D'/'A'/'I'/'Z'/'f'` cases of `print_insn_arg`.
  - The opcode search is two-phase: try short opcodes from the first byte, then fetch 16 bits for longer opcode IDs.
  - Error handling is intentionally coarse: unreadable memory returns `-1` after longjmp.
