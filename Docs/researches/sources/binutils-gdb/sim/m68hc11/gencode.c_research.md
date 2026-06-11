# Research: sources/binutils-gdb/sim/m68hc11/gencode.c

Source group: `group-000627-2b83c34b00da`
Grouped report: `Docs/researches/groups/group-000627-2b83c34b00da_research.md`

## `sources/binutils-gdb/sim/m68hc11/gencode.c`
- Purpose: build-time code generator that emits the 68HC11/68HC12 instruction interpreters and cycle tables from declarative opcode tables.
- Important symbols/config: `struct m6811_opcode_pattern`, `struct m6811_opcode_def`, large opcode tables per page/CPU, and generator helpers `gen_fetch_operands`, `gen_save_result`, `gen_interp`, `gen_cycle_table`, `gen_interpreter`.
- Dependencies: `opcode/m68hc11.h`, `libiberty`, standard I/O/string support, and the operand mini-language encoded in `operands`/`insn_pattern` strings.
- Integration role: produces the C interpreter source that `interp.c` later installs as `cpu_interp_m6811` or `cpu_interp_m6812`; it is ABI-relevant because it defines executed instruction semantics and cycle accounting.
- Risks: the generator is stringly-typed and fragile by design; `print` uses `vsprintf` into a fixed buffer; instruction-size consistency checking is present but disabled with `#if 0`; typo-level mistakes in tables can silently become generated semantics.
- Study notes: the operand DSL is the core concept here; understand `gen_fetch_operands` and `gen_save_result` before reading the large opcode tables.
