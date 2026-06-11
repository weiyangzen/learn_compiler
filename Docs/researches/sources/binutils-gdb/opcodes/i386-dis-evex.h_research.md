# Research: sources/binutils-gdb/opcodes/i386-dis-evex.h

Source group: `group-000547-1960e80009b1`
Grouped report: `Docs/researches/groups/group-000547-1960e80009b1_research.md`

## `sources/binutils-gdb/opcodes/i386-dis-evex.h`
- Purpose: master EVEX opcode dispatch matrix for the i386 disassembler. `evex_table[][256]` defines per-map opcode-byte routing for `EVEX_0F`, `EVEX_0F38`, `EVEX_0F3A`, `EVEX_MAP4_`, `EVEX_MAP5_`, and `EVEX_MAP6_`.
- Important symbols: `evex_table`, plus pervasive routing macros `PREFIX_TABLE`, `VEX_W_TABLE`, `VEX_LEN_TABLE`, `EVEX_LEN_TABLE`, `REG_TABLE`, `MOD_TABLE`, `X86_64_TABLE`, and `Bad_Opcode`. Some entries are direct leaves; many are gateways to the other EVEX headers.
- Dependencies: all subordinate EVEX tables in this work item, plus older VEX/prefix/x86-64 tables referenced by name and the external `struct dis386` decode engine.
- Integration role: this is the spine of EVEX decode. After prefix parsing determines the map/opcode byte, the disassembler lands here and then follows nested dispatch by prefix, W, vector length, ModRM.reg/mod, or architecture mode until it reaches a final mnemonic/operand template.
- Risks: highly sparse 256-entry maps make positional accuracy everything. The mixture of direct leaf entries and multi-stage delegation is compact but difficult to audit. New ISA additions across map4/5/6 can easily conflict with existing routing if comments and indices drift.
- Study notes: read row comments as opcode hex ranges. For any interesting opcode, trace `evex_table -> subtable macro -> final leaf`; that is the real decode path, and it often spans three or four headers.
