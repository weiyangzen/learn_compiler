# Research: sources/binutils-gdb/opcodes/i386-dis-evex-prefix.h

Source group: `group-000547-1960e80009b1`
Grouped report: `Docs/researches/groups/group-000547-1960e80009b1_research.md`

## `sources/binutils-gdb/opcodes/i386-dis-evex-prefix.h`
- Purpose: prefix-qualified EVEX decode tables. Each table chooses a mnemonic or subtable based on legacy SIMD prefix class for a specific opcode.
- Important symbols: many `PREFIX_EVEX_*` families, especially `PREFIX_EVEX_0F2E/2F/5B/7E`, `PREFIX_EVEX_0F38xx`, `PREFIX_EVEX_0F3Axx`, and EVEX map4/map5/map6 prefix tables. Strings embed formatter directives like `%X`, `%XY`, `%XZ`, `%LQ|`.
- Dependencies: `VEX_W_TABLE`, `VEX_LEN_TABLE`, `PREFIX_TABLE`, `MOD_TABLE`, operand/fixup tokens (`MaskG`, `Rtmm`, `DistinctDest_Fixup`, `EXxEVexS/R`, `CMP`, etc.).
- Integration role: this is the largest EVEX refinement layer after top-level opcode selection. It handles prefix-sensitive scalar/vector conversions, BF16/HF8/BF8 families, AMX/tile row ops, compare forms, and APX/map4 extensions.
- Risks: correctness is split between data here and a formatter elsewhere that interprets mnemonic templates and operand descriptors. The tables are sparse and heterogeneous, so inserting new instructions has high collision risk.
- Study notes: many entries are only redirects to narrower W or length tables; do not assume a mnemonic leaf just because a prefix table exists. The table comments are the only stable link between caller and callee names.
