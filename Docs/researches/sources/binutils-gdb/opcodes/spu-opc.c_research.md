# Research: sources/binutils-gdb/opcodes/spu-opc.c

Source group: `group-000578-0b34af8fcf74`
Grouped report: `Docs/researches/groups/group-000578-0b34af8fcf74_research.md`

## `sources/binutils-gdb/opcodes/spu-opc.c`
- Purpose: materializes the SPU opcode table from the shared instruction definition include file.
- Important symbols/configuration: `spu_opcodes[]`, `spu_num_opcodes`, and the local `APUOP`/`APUOPFB` macro adapters that map entries from `opcode/spu-insns.h` into `struct spu_opcode`.
- Dependencies: `opcode/spu.h` for `struct spu_opcode`; `opcode/spu-insns.h` for the actual instruction inventory and per-instruction metadata.
- Integration role: acts as the single compiled source of truth for SPU opcode metadata that `spu-dis.c` consumes via extern declarations.
- Risks: correctness is almost entirely delegated to the included table file and the expected macro signature; any schema drift between `spu-insns.h` and these adapters silently breaks the generated table shape.
- Study notes: this is a classic X-macro table builder. The interesting logic is not here, but in how the include file is structured and reused.
