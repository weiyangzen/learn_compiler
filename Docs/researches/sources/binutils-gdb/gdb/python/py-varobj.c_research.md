# Research: sources/binutils-gdb/gdb/python/py-varobj.c

Source group: `group-000344-00eb9e4a7ed3`
Grouped report: `Docs/researches/groups/group-000344-00eb9e4a7ed3_research.md`

## `sources/binutils-gdb/gdb/python/py-varobj.c`
- Purpose: adapts Python pretty-printer child iterators into GDB’s `varobj_iter` interface for dynamic varobj expansion.
- Important symbols: `py_varobj_iter` stores the owning `varobj`, the Python iterator, the next raw index, and a snapshot of `value_print_options`; `next()` consumes Python `(name, value)` tuples and converts each child value with `convert_value_from_python`.
- Configuration/behavior: if Python iteration ends normally, `next()` returns `NULL`; if a Python `gdb.MemoryError` is raised, it synthesizes a placeholder child named like `"<error at N>"` using the error text; other Python errors print the stack and abort iteration.
- Dependencies: `varobj.h`, `varobj-iter.h`, `valprint.h`, and `python-internal.h`; uses `gdbpy_enter_varobj` and `gdbpy_current_print_options` restoration to execute printer code in the right context.
- Integration role: `py_varobj_get_iterator` checks for a printer `children` attribute, calls it, obtains a Python iterator, and wraps it in `py_varobj_iter` so MI/TUI/CLI varobj consumers can enumerate Python-defined children.
- Risks: expects each yielded item to parse as `"sO"`; malformed printer output triggers an error; conversion of child values is eager and can fail per child; iterator teardown must reacquire the Python context before `Py_XDECREF`.
- Study notes: this file is narrow but important for debugger UI behavior, especially how it degrades memory errors into synthetic children rather than hard-failing the entire listing.
