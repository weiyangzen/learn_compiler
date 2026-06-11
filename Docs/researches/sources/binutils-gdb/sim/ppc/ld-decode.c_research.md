# Research: sources/binutils-gdb/sim/ppc/ld-decode.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/ld-decode.c`
- Purpose: loader for instruction-decode rule tables controlling how `igen` chooses opcode fields and decode code shape.
- Important symbols: `decode_type_map`, `decode_gen_map`, `force_decode_gen_type`, `load_decode_table`; optional `MAIN` dumper.
- Dependencies: `table.h`, `misc.h`, `lf.h`, `dumpf.h`, `ld-decode.h`.
- Integration role: parses per-level decode expansion rules that later drive `ld-insn.c` tree construction and codegen style (`array`, `switch`, `goto-switch`, etc.).
- Risks/study notes: `op_options` is overloaded and parsed through multiple name maps; override mode via `force_decode_gen_type` can silently replace file-specified generation strategy.
