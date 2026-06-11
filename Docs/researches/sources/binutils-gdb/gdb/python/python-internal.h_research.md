# Research: sources/binutils-gdb/gdb/python/python-internal.h

Source group: `group-000344-00eb9e4a7ed3`
Grouped report: `Docs/researches/groups/group-000344-00eb9e4a7ed3_research.md`

## `sources/binutils-gdb/gdb/python/python-internal.h`
- Purpose: central private header for GDB’s Python integration, defining compatibility wrappers, initialization machinery, core RAII helpers, public internal APIs, and registry utilities used across `py-*.c` files.
- Important symbols: `gdbpy_ref<>`-centric wrappers such as `gdbpy_call_method`, `gdb_PyArg_ParseTupleAndKeywords`, `gdbpy_type_ready`; lifecycle/exception classes `gdbpy_initialize_file`, `gdbpy_err_fetch`, `gdbpy_enter`, `gdbpy_allow_threads`, `gdbpy_gil`; many extern declarations for Python object converters and module functions; `py_none/py_true/py_false/py_notimplemented`.
- Configuration/compatibility: aggressively normalizes Python/C API differences across Python versions and platforms by undefining conflicting feature macros before `Python.h`, backfilling `Py_NewRef`, wrapping deprecated/const-incorrect APIs, and conditionally including `python-limited-api-missing.h` when `Py_LIMITED_API` is active.
- Dependencies: pulls in GDB extension/registry infrastructure and forward-declares or includes many core GDB types; it is the convergence point for nearly every Python integration unit.
- Integration role: enforces local conventions. Examples visible here: never call raw `PyObject_CallMethod` or `PyType_Ready`; use `gdbpy_type_ready` so types are also registered in the right module; use `gdbpy_enter` to establish GIL, active extension language, ambient architecture, and error preservation.
- Risks: this header encodes many policy decisions as compile-time poisoning and wrappers, so misuse bypassing it can create subtle ABI/refcount bugs; `gdbpy_initialize_file::initialize_all` optionally reverses init order via environment variable, which affects all Python subsystem registration; registry templates assume tracked Python objects can be invalidated by simply nulling their backing pointer unless a custom invalidator is supplied.
- Study notes: this is the best file to map subsystem boundaries. The extern list shows major extension surfaces: values, frames, xmethods, varobjs, MI serialization, program spaces, architectures, and ownership registries.
