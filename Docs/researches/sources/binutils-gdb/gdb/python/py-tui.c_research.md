# Research: sources/binutils-gdb/gdb/python/py-tui.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-tui.c`
- Purpose: enables Python-defined TUI windows and exposes `gdb.TuiWindow` wrappers for rendering, scrolling, clicking, writing, and title management.
- Important symbols: `gdbpy_tui_window` is the Python-visible wrapper; `tui_py_window` subclasses `tui_win_info` and forwards lifecycle/render/scroll/click hooks into Python methods on the user object; `gdbpy_tui_window_maker` stores user constructors and registers them with the TUI; `gdbpy_register_tui_window` is the public entry point.
- Dependencies: compiled only under `#ifdef TUI`; curses window management, TUI layout/rendering APIs, observer/event system, Python interpreter embedding.
- Integration role: lets Python extend the ncurses TUI with custom panes while still participating in GDB’s TUI refresh/layout machinery.
- Risks: wrapper validity depends on both `window != nullptr` and `tui_active`; Python callbacks are optional and failure is logged via `gdbpy_print_stack`; lifetime management is subtle because C++ window objects, Python wrappers, and Python user objects reference one another and must be cleaned up under the GIL.
- Study notes: rendering writes to an inner curses window to preserve borders; `write(full_window=True)` erases before output; finalization invalidates all registered window makers so their stored Python constructors can be released safely.
