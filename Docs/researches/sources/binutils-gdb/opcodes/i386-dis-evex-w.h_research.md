# Research: sources/binutils-gdb/opcodes/i386-dis-evex-w.h

Source group: `group-000547-1960e80009b1`
Grouped report: `Docs/researches/groups/group-000547-1960e80009b1_research.md`

## `sources/binutils-gdb/opcodes/i386-dis-evex-w.h`
- Purpose: W-bit-dependent EVEX decode tables, often with further nested length/prefix dispatch.
- Important symbols: `EVEX_W_0F6F_P_*`, `EVEX_W_0F7E_P_1`, `EVEX_W_0FD6`, `EVEX_W_0F3819_L_n`, `EVEX_W_0F3A18_L_n`, `EVEX_W_MAP4_F8_*`, `EVEX_W_MAP6_80`, `EVEX_W_MAP6_81`.
- Dependencies: `EVEX_LEN_TABLE`, `VEX_LEN_TABLE`, `PREFIX_TABLE`, operand descriptors like `EXEvexHalfBcstXmmq`, `EXxEVexR/S`, `MaskR`, `XMScalar`, and `struct dis386`.
- Integration role: major compression layer for opcode families where EVEX.W selects operand width, element type, or even a different instruction family. Many top-level map entries terminate here.
- Risks: W does not mean one thing uniformly; sometimes it selects integer width, sometimes lane shape, sometimes a wholly different mnemonic. That makes copy/paste maintenance particularly error-prone.
- Study notes: follow decode chains from `i386-dis-evex.h` into this file when an opcode entry says `VEX_W_TABLE(...)`; many “leaf” EVEX instructions are actually resolved here rather than in the main table.
