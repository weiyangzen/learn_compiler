# Research: sources/binutils-gdb/gprofng/src/DbeArray.h

Source group: `group-000465-6a3aeb6ff32d`
Grouped report: `Docs/researches/groups/group-000465-6a3aeb6ff32d_research.md`

## `sources/binutils-gdb/gprofng/src/DbeArray.h`
Purpose: simple growable array template with manual storage management.

Important symbols/configuration: fields `data`, `count`, `limit`; API is `append`, `get`, `allocate`, `size`, `reset`. Capacity doubles in `resize`.

Dependencies: only template code here, but `memcpy` is used without an explicit include in this header.

Integration role: lightweight internal container for POD-like storage where the project does not use STL containers.

Risks: `allocate()` increments `count` before `resize(count)`, and `resize()` copies `sizeof(ITEM) * count`; if growth happens, that copies past the old initialized range and potentially past the old allocation. Also uses `memcpy` for arbitrary `ITEM`, so non-trivial types are unsafe. No bounds checks beyond `get`, no shrink, no copy/move semantics.

Study notes: treat this as POD-only and scrutinize all call sites for growth behavior; the copy bug is the first thing to verify in downstream usage.
