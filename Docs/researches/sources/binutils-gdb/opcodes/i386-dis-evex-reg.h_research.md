# Research: sources/binutils-gdb/opcodes/i386-dis-evex-reg.h

Source group: `group-000547-1960e80009b1`
Grouped report: `Docs/researches/groups/group-000547-1960e80009b1_research.md`

## `sources/binutils-gdb/opcodes/i386-dis-evex-reg.h`
- Purpose: ModRM.reg extension tables for EVEX decode groups.
- Important symbols: `REG_EVEX_0F71/72/73` for immediate shifts/rotates; `REG_EVEX_0F38C6/C7_L_2` for gather/scatter prefetch forms; `REG_EVEX_MAP4_80/81/83/F6/F7/FE/FF` for MAP4 arithmetic/system opcode groups; `REG_EVEX_MAP4_8F` delegates to a W-table.
- Dependencies: `REG_TABLE`, nested `VEX_W_TABLE`, and formatter/fixup tokens such as `%NF`, `%NEccmp`, `%NEctest`, `PUSH2_POP2_Fixup`.
- Integration role: this mirrors classic x86 grouped opcodes under EVEX/APX-style encodings, letting one opcode byte fan out by ModRM.reg.
- Risks: group tables are structurally compact but semantically dense; a single misplaced reg slot changes the decoded instruction family. The `%NF`/`%NE...` templates imply hidden flag/condition-code formatting logic outside this file.
- Study notes: read these as “group opcode” tables, not independent opcodes. The MAP4 groups are the clearest place where EVEX is carrying non-vector ISA extensions.
