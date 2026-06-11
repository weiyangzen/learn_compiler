# Research: sources/binutils-gdb/gdb/python/py-framefilter.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-framefilter.c`
- Purpose: drives Python frame filters and decorators for CLI/MI backtraces, argument/local printing, and elided frame trees.
- Important symbols: `extract_sym`/`extract_value` interpret Python “Symbol Value” protocol objects; `enumerate_args` and `enumerate_locals` materialize filtered args/locals; `py_print_frame` renders one decorated frame, including recursive `elided()` children; `bootstrap_python_frame_filters` imports `gdb.frames.execute_frame_filters`; `gdbpy_apply_frame_filter` is the public entrypoint.
- Dependencies: UI output (`ui_out`, MI/CLI formatting), stack/frame/symbol/value printing, source lookup, minimal symbols, language selection, Python callbacks, and `frame_info_to_frame_object` from `py-frame.c`.
- Integration role: main bridge between Python-defined frame decorators and GDB’s native backtrace/MI printers; handles both rich CLI output and structured MI output.
- Risks: correctness depends on Python decorators obeying expected callback contracts (`inferior_frame`, `function`, `frame_args`, `frame_locals`, `elided`); symbol-only vs synthetic string/value paths can affect language and value lookup; error handling is intentionally per-frame to avoid aborting the whole backtrace.
- Study notes: read `gdbpy_apply_frame_filter` first, then `py_print_frame`, then the arg/local helpers; MI/CLI branching is pervasive and explains much of the complexity.
