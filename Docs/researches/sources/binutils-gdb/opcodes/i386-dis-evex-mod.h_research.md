# Research: sources/binutils-gdb/opcodes/i386-dis-evex-mod.h

Source group: `group-000547-1960e80009b1`
Grouped report: `Docs/researches/groups/group-000547-1960e80009b1_research.md`

## `sources/binutils-gdb/opcodes/i386-dis-evex-mod.h`
- Purpose: small ModRM.mod dispatch tables for EVEX opcodes whose register and memory forms decode differently.
- Important symbols: `MOD_EVEX_MAP4_60`/`61` for `movbeS`; `MOD_EVEX_MAP4_F8_P_1` and `_P_3` for `enqcmds`/`enqcmd` plus nested `EVEX_W_MAP4_F8_*` tables.
- Dependencies: `MOD_TABLE` callers in the main EVEX map, `VEX_W_TABLE` for width-dependent register forms, and operand descriptors like `Gv`, `Mv`, `Ev`, `Gva`, `M`.
- Integration role: this is a narrow refinement layer after opcode-map selection, used only where ModRM addressing class changes the instruction family.
- Risks: easy to misread because the file is only partial group tables, not standalone decode logic. Wrong slot ordering would swap register and memory semantics.
- Study notes: compare these entries with the `PREFIX_EVEX_MAP4_F8` and `EVEX_MAP4_60/61` references in `i386-dis-evex.h`; this file only handles the final mod split.
