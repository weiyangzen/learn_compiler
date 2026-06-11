# Research: sources/binutils-gdb/gdb/python/py-membuf.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-membuf.c`
- Purpose: wraps raw inferior-memory bytes in a Python object that backs a `memoryview`, used by `Inferior.read_memory`.
- Important symbols: `membuf_object` stores `buffer`, source `addr`, and `length`; `gdbpy_buffer_to_membuf` creates the object then returns `PyMemoryView_FromObject`; `get_buffer` fills a `Py_buffer` with contiguous char-format data; `mbpy_str` provides a descriptive string.
- Dependencies: Python buffer protocol plus `python-internal.h` helpers and `gdbpy_enter::get_gdbarch()` for address formatting.
- Integration role: data transport layer between GDB memory reads and Python consumers that want zero-copy-ish buffer semantics.
- Risks: ownership is delicate because the exposed object is usually accessed through a `memoryview`; buffer mutability/read-only flags are fixed here (`readonly=0` in `PyBuffer_FillInfo`), so semantics depend on Python-side use.
- Study notes: the returned object to Python is typically the memoryview, not the raw `gdb.Membuf` instance.
