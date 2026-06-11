# Research: sources/binutils-gdb/opcodes/i386-dis-evex-len.h

Source group: `group-000547-1960e80009b1`
Grouped report: `Docs/researches/groups/group-000547-1960e80009b1_research.md`

## `sources/binutils-gdb/opcodes/i386-dis-evex-len.h`
- Purpose: EVEX vector-length dispatch tables. Each `evex_len_table[][3]` entry selects a leaf instruction or another subtable based on EVEX length state.
- Important symbols: named tables such as `EVEX_LEN_0F7E_P_1_W_0`, `EVEX_LEN_0F3816`, `EVEX_LEN_0F385A`, `EVEX_LEN_MAP6_80_W_0`. Leaves include mnemonics like `vmovd`, `vpermp`, `vbroadcast*`, `vbmacor16x16x16`.
- Dependencies: `struct dis386`, `Bad_Opcode`, and nested dispatch macros like `VEX_W_TABLE`, `PREFIX_TABLE`, `REG_TABLE`, `X86_64_EVEX_PFX_TABLE`.
- Integration role: this is a mid-level router used when opcode meaning depends on `L/L'` rather than only opcode byte or W bit. It is referenced from the top-level EVEX map and from W-specific tables.
- Risks: very sparse tables with many `Bad_Opcode` sentinels; maintenance is index-sensitive because comment labels are effectively the schema. Several entries duplicate length-1 and length-2 behavior, so accidental divergence is easy.
- Study notes: treat the three slots as length variants, not three unrelated opcodes. Many entries are only valid for one length and intentionally reject the others.
