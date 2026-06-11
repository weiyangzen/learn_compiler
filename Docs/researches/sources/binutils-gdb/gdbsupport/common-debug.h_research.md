# Research: sources/binutils-gdb/gdbsupport/common-debug.h

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/common-debug.h`
- Purpose: debug logging declarations plus RAII helpers/macros for structured “start/end” or “enter/exit” tracing.
- Important symbols: `debug_printf`, `debug_vprintf`, `debug_prefixed_*`, `debug_print_depth`, template `scoped_debug_start_end`, `make_scoped_debug_start_end`, and convenience macros.
- Dependencies: `std::optional`, `string_vprintf`, `gdb_assert`, preprocessor helpers.
- Integration role: gives modules a uniform pattern for hierarchical debug output with indentation.
- Risks/study notes: `scoped_debug_start_end` reads the debug-enable predicate at both construction and destruction, so start/end logging can intentionally differ; move support disables destructor side effects on moved-from objects.
