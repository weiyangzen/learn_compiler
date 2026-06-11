# Research: sources/binutils-gdb/sim/d10v/gencode.c

Source group: `group-000609-88c53c13d903`
Grouped report: `Docs/researches/groups/group-000609-88c53c13d903_research.md`

## `sources/binutils-gdb/sim/d10v/gencode.c`
Purpose: Build-time code generator for D10V opcode metadata and stub declarations.

Important symbols/configuration: `write_header` emits `simops.h` prototypes (`OP_<opcode>`). `write_template` emits skeletal opcode handler bodies for manual filling. `write_opcodes` emits `table.c`, populating `struct simops Simops[]` from `d10v_opcodes` and `d10v_operands`. `check_opcodes` prints duplicate opcode warnings during generation.

Dependencies: Consumes opcode tables from `opcode/d10v.h`; output is wired into the build by `local.mk`.

Integration role: The runtime decoder in `interp.c` depends on generated `Simops[]` and handler prototypes. This generator is the source of truth for instruction mask/opcode/operand extraction metadata.

Risks: It assumes operand metadata shape and hardcodes up to three printed operands in the template path. Duplicate opcode detection is only diagnostic to stderr, not fatal. Generated C is format-sensitive and tied to D10V opcode table conventions.

Study notes: Useful for understanding where `simops.h` and `table.c` come from. For decode bugs, compare generated operand triples (`shift,bits,flags`) against `get_operands` in `interp.c`.
