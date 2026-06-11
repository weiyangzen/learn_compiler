# Research: sources/binutils-gdb/sim/common/dv-glue.c

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/dv-glue.c`
- Purpose: implements a simple hardware “glue” device for the simulator device tree, exposing memory-mapped output registers and interrupt-style ports that can either mirror inputs (`glue`) or apply bitwise combinational logic (`glue-and`, `glue-or`, `glue-xor`).
- Important symbols: `struct hw_glue` stores type, input/output register state, register mapping, and port counts; `hw_glue_finish` binds callbacks, parses `reg` and optional `interrupt-ranges`, allocates buffers, and selects `glue_io`/`glue_and`/`glue_or`/`glue_xor`; `dv_glue_descriptor[]` registers several names, including unimplemented ones.
- Dependencies/integration: built on `hw-main.h` services for properties, bus attachment, port events, tracing, and per-device allocation; it is configured through device-tree-style properties and connected through `int[...]` ports.
- Risks/study notes: `glue-nand`, `glue-nor`, and `glue-not` are advertised in the descriptor table but abort as unimplemented; register I/O uses `H2BE_4`/`BE2H`-style 32-bit conversions despite comments describing target-word-sized registers; `hw_glue_io_write_buffer` indexes with `% max_nr_ports` rather than `% glue->nr_outputs`, so safety depends on upstream address-range enforcement.
