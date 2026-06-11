# Research: sources/binutils-gdb/gdb/python/py-dap.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-dap.c`
- Registers a `dap` interpreter implemented in Python via module `gdb.dap`.
- Important symbols: `dap_interp` subclass of `interp`, helper `call_dap_fn`, methods `do_init` and `pre_command_loop`, factory registration in `INIT_GDB_FILE(py_interp)`.
- Dependencies: interpreter framework, `cli_ui_out`, Python import/call helpers, `current_ui`.
- Integration role: thin C++ bootstrap that hands control to Python for Debug Adapter Protocol behavior.
- Risks/study notes: guarded by `PY_VERSION_HEX >= 0x03050000` and `CXX_STD_THREAD`; no-thread builds hard-fail at runtime for DAP. `exec()` intentionally ignores commands.
