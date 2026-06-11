# Research: sources/binutils-gdb/gdb/python/py-prettyprint.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-prettyprint.c`
- Purpose: bridges GDB value printing to Python pretty-printers. It locates a printer, calls `to_string` / `children` / `display_hint`, and formats output into `ui_file`.
- Important symbols: `find_pretty_printer*` search printer lists in objfiles, current progspace, then module-global `gdb.pretty_printers`; `pretty_print_one_value` accepts string, lazy string, `None`, or replacement `gdb.Value`; `print_string_repr` and `print_children` implement formatting policy; `gdbpy_print_options` exports current print options to Python; `printer_object_type` defines `gdb.ValuePrinter`.
- Dependencies: Python C API, `value_print_options`, `common_val_print`, `val_print_string`, objfile/progspace Python wrappers, language printers, `gdbpy_ref<>`, `gdbpy_enter`, and style helpers for error display.
- Integration role: central runtime for Python visualizers used by CLI value printing, varobj/MI visualizers, and Python-side access to active print settings via `gdb.print_options()`.
- Risks: printer search order is policy-critical; errors in any objfile printer list abort search; Python `children` iterators are trusted to yield `(name, value)` tuples and bad user code is only caught at runtime; `print_children` mixes map/array formatting with recursion/depth limits, so off-by-one or summary-mode behavior is easy to regress; `gdbpy_print_options` sets `"deref_refs"` twice.
- Study notes: `gdbpy_current_print_options` is a scoped global used to make nested printing observe the caller’s settings; `display_hint` only affects formatting conventions, not printer selection; lazy strings and replacement values are first-class paths, not error cases.
