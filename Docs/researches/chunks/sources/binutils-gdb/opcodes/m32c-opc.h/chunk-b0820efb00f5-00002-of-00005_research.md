## Chunk `sources/binutils-gdb/opcodes/m32c-opc.h` (partial)

This chunk is a dense catalog of `M32C_INSN_*` symbolic instruction variants for the M32C target. It does not show executable logic; instead it enumerates opcode/form identifiers across many operand-size and addressing-mode combinations. The visible families include `OR`, `NOT`, `NEG`, `MULU`, `MUL`, `MOVX`, `MOVA`, `MOV`, and `MIN`.

Important visible naming structure:
- Operation and width: `OR32_W`, `OR16_B`, `MOV32_L`, `MIN32_W`, etc.
- Source/destination typing: `SRC16`, `SRC32`, `DST16`, `DST32`.
- Addressing/encoding mode tokens: `RN_DIRECT`, `AN_DIRECT`, `AN_INDIRECT`, `AN_RELATIVE`, `SB_RELATIVE`, `FB_RELATIVE`, `ABSOLUTE`.
- Encoding-width/prefix markers: `16_8`, `16_16`, `16_24`, `24_8`, `24_16`, `24_24`, `32_8`, `40_16`, `48_24`, plus `PREFIXED` vs `UNPREFIXED`.
- Data-class suffixes: `QI`, `HI`, `SI`, and special immediate/address forms like `IMM_G`, `IMM_S`, `IMM_Z`, `IMM4_Q`, `S_IMM8`, `MOVA_SI`.
- Register fragments and special operands appear explicitly in names: `R0L`, `R0H`, `R1L`, `A0`, `A1`, `R3R1`, `R2R0`, `DSPSP`.

Dependencies and integration role:
- This header chunk is effectively a shared vocabulary for the M32C opcode layer. Other encoder/decoder, assembler, disassembler, or table-driven opcode-selection code will depend on these exact identifiers and likely their declaration order.
- The identifiers encode operand form metadata directly in the symbol name, so downstream code can map instruction semantics to specific storage/addressing combinations without extra schema visible here.

Risks:
- The file is highly repetitive and appears to encode a large Cartesian product of operand forms; that makes omissions, duplicates, and ordering-sensitive regressions easy to introduce.
- Because the semantic differences live mostly in naming, small token changes like `SB_RELATIVE` vs `FB_RELATIVE` or `QI` vs `HI` are easy to misread.
- Numeric enum values are not visible in this chunk, so any consumer relying on stable ordering would be fragile.

Study notes:
- Read these symbols as structured records rather than flat names: `OP` + `size` + `encoding width` + `src mode` + `dst mode`.
- Group by family first (`MOV*`, `MUL*`, `MIN*`), then by width (`B/W/L`), then by prefix and addressing-mode axes.
- Special-case instruction groups worth separate attention are the split-byte movers (`MOVHH/MOVHL/MOVLH/MOVLL`), address movers (`MOVA*`), stack/displacement forms (`DSPSP`), and immediate-class variants (`IMM_G`, `IMM_S`, `IMM_Z`, `IMM4_Q`).
