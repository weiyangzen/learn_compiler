# Research: sources/binutils-gdb/gdb/python/py-ref.h

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-ref.h`
- Purpose: RAII/reference-ownership utilities for Python objects plus a mixin for C extension objects that want a Python-visible `__dict__`.
- Important symbols: `gdbpy_ref_policy` maps `incref`/`decref` to `Py_INCREF`/`Py_DECREF`; `gdbpy_ref<T>` aliases `gdb::ref_ptr`; `gdbpy_dict_wrapper` stores a manual `dict` and provides helpers/macros for `__dict__` getter and custom `tp_getattro`/`tp_setattro`.
- Dependencies: `gdbsupport/gdb_ref_ptr.h`, `python-traits.h`.
- Integration role: foundational utility used throughout these files for safe Python reference management and dictionary-backed extension objects like `gdb.Progspace` and `gdb.Field`.
- Risks: objects using `gdbpy_dict_wrapper` must remember both to allocate the dict and to wire the custom attribute access hooks; this is not Python’s normal `tp_dictoffset` path.
- Study notes: `compute_addr` exists to support generic attribute/dict helpers elsewhere in the Python subsystem.
