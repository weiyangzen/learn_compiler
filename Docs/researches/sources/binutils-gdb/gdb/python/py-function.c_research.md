# Research: sources/binutils-gdb/gdb/python/py-function.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-function.c`
- Purpose: implements Python-backed convenience functions as `gdb.Function`, registering them into GDB’s internal function table.
- Important symbols: `convert_values_to_python` converts GDB `value*` argv to a Python tuple; `fnpy_call` invokes the Python object’s `invoke` method and converts the result back to a GDB value; `fnpy_init` extracts the function name and docstring, then calls `add_internal_function`.
- Dependencies: value conversion helpers, Python call/exception helpers, CLI internal-function registration, charset/docstring normalization, and current language/architecture state via `gdbpy_enter`.
- Integration role: lets Python objects participate in expression evaluation as debugger-side functions, not just commands.
- Risks: missing or malformed `invoke` results escalate as GDB errors; registration happens during Python object init, so repeated/duplicate names depend on `add_internal_function` semantics outside this file; docstring extraction is opportunistic.
- Study notes: the important boundary is `fnpy_call`, where Python execution is re-entered from GDB expression evaluation.
