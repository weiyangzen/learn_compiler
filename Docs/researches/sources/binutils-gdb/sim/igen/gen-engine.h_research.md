# Research: sources/binutils-gdb/sim/igen/gen-engine.h

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/igen/gen-engine.h`
- Purpose: interface for engine code generation.
- Important symbols/config: declares `gen_engine_h`, `gen_engine_c`, and `print_engine_run_function_header`.
- Dependencies: generator type definitions such as `gen_table`, `insn_table`, `cache_entry`, and `function_decl_type`.
- Integration role: lets other generator passes request engine declarations and definitions.
- Risks: none directly; it is a thin declaration header.
- Study notes: useful as the entry point list for engine generation.
