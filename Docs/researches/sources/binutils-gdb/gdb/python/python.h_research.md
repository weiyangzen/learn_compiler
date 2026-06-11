# Research: sources/binutils-gdb/gdb/python/python.h

Source group: `group-000345-355d4bc9280d`
Grouped report: `Docs/researches/groups/group-000345-355d4bc9280d_research.md`

## `sources/binutils-gdb/gdb/python/python.h`
- Purpose: minimal public header for generic GDB-side Python integration.
- Important symbols: exports `extension_language_python`, `python_cmd_element`, and `gdbpy_current_objfile`.
- Integration role: lets non-Python-specific GDB code reference the Python extension language definition, the `python` command element, and the transient “current objfile while autoloading/executing objfile scripts” state.
- Risks: `gdbpy_current_objfile` is explicitly only valid during `gdbpy_source_objfile_script` / `gdbpy_execute_objfile_script`; any broader use would be unsafe.
- Study notes: this header is intentionally narrow; most implementation detail lives in `python.c` and internal Python headers.
