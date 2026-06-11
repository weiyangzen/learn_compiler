# Research: sources/binutils-gdb/sim/cr16/gencode.c

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/cr16/gencode.c`
Purpose: build-time code generator for CR16 opcode glue, emitting either function prototypes (`-h`), stub templates (`-t`), or the runtime `Simops[]` table. Important symbols are `write_header`, `write_template`, `write_opcodes`, `cr16_instruction`, `NUMOPCODES`, and the generated `OP_<match>_<bits>` naming convention that binds decoded opcodes to semantic handlers. Dependencies are `opcode/cr16.h` plus build integration from `local.mk`; it does not execute in the simulator, but shapes generated headers and tables consumed at runtime. Study note/risk: this is stringly codegen with manual operand counting and formatting; any opcode-table schema change in `opcode/cr16.h` can silently break generated names or table layout.
