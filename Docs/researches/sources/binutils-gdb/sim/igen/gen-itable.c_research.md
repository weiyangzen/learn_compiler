# Research: sources/binutils-gdb/sim/igen/gen-itable.c

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/gen-itable.c`
- Purpose: generates a static metadata table for all instructions, plus enums and name arrays for flags, options, and processors.
- Important symbols: `gen_itable_h`, `gen_itable_c`, `itable_print_enum`, `itable_print_names`, `itable_h_insn`, `itable_c_insn`, and local `itable_info` size tracking.
- Dependencies/config: walks `insn_table` via `insn_table_traverse_insn`, uses `filter_*` iteration, and depends on `options.module.itable.prefix` for symbol naming and macro aliases.
- Integration role: creates the profiling/trace/metadata backing used elsewhere through `MY_INDEX` and `itable[...]` lookups.
- Risks/study notes: enum/name emission assumes stable filter iteration order. The generated fixed-size `flag[]`, `option[]`, and `processor[]` arrays intentionally append a dummy element to avoid zero-sized initializers.
