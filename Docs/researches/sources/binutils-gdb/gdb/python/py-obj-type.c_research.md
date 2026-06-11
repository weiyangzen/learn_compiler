# Research: sources/binutils-gdb/gdb/python/py-obj-type.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-obj-type.c`
- Purpose: helper layer for retrieving fully qualified Python type names in a version- and ABI-aware way.
- Important symbols: `gdb_py_tp_name` selects among `PyType_GetFullyQualifiedName` (3.13+), `tp_name` for non-heap types, `PyType_GetQualName` (3.11+), or direct `PyHeapTypeObject::ht_qualname` fallback; `gdbpy_py_obj_tp_name` applies that to `Py_TYPE(self)`.
- Dependencies: Python C API version macros and `py-obj-type.h`.
- Integration role: centralizes user-visible type-name extraction used in error messages and repr helpers across the Python binding layer.
- Risks: returns `const char *` backed by Python objects obtained inside the function; the code assumes `PyUnicode_AsUTF8AndSize` result remains usable long enough for immediate consumption, but it does not hold explicit references after return.
- Study notes: this file is about compatibility across Python 3.10–3.13+ and stable-ABI differences, not GDB logic.
