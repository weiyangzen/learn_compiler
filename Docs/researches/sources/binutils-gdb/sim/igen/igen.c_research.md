# Research: sources/binutils-gdb/sim/igen/igen.c

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/igen.c`
- Purpose: main driver and CLI for the generator; also implements common naming/signature/trace/include emission helpers used across modules.
- Important symbols: `main`, `do_gen`, `print_semantic_function_formal/actual/type`, `print_icache_function_formal/actual/type`, `print_function_name`, `print_my_defines`, `print_itrace`, `print_include*`, and output routines like `gen_semantics_h/c`, `gen_icache_h/c`, `gen_idecode_h/c`, `gen_run_c`.
- Dependencies/config: orchestrates `load_insn_table`, `load_decode_table`, `load_cache_table`, `make_gen_tables`, and all `gen-*` emitters. The `-G`, `-P`, `-S`, `-W`, `-M`, `-F`, `-N`, and output-selector options all mutate global `options`.
- Integration role: this is the executable entrypoint and the repository’s naming/signature policy center. Other generator modules rely on its helper routines instead of duplicating C signature logic.
- Risks/study notes: option parsing contains backward-compatibility aliases and some brittle string handling. Several code paths explicitly admit bit-rot, especially icache/jump-engine combinations. `-x` expansion is lazily triggered for some outputs, so generation order matters.
