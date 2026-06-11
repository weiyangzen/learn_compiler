# Research: sources/binutils-gdb/gprof/gprof.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/gprof.c`
Purpose: main program entrypoint; parses CLI options, initializes symbol/profile state, reads one or more profile files, and dispatches output modes.

Important symbols/configuration: global option state (`ignore_static_funcs`, `line_granularity`, `file_format`, `output_style`, etc.), `long_options`, `usage`, `main`, `symtab_init`, `done`. `symtab_init` chooses symbol source precedence: external symbol table, line granularity, or function symbols from the executable.

Dependencies/integration: orchestrates `core_init`, `core_get_text_space`, `gmon_out_read/write`, `hist_assign_samples`, `cg_assemble`, output modules, source-search path handling, and symbol-ID filtering. Excludes profiling internals like `_mcount` by default.

Risks/study notes: some options modify arc data in place, so `--function-ordering` and `--file-ordering` are intentionally mutually exclusive. Output auto-selection depends on observed input record kinds. There is a likely formatting bug in the unknown file format error path (`fprintf` argument order looks reversed).
