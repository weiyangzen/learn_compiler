# Research: sources/binutils-gdb/gprofng/src/IndexMap2D.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/IndexMap2D.h`
- Purpose: simple sparse-ish 2D index map implemented as `Vector<Vector<Value_t>*>`.
- Behavior: `put()` auto-expands outer/inner vectors by index; `get()` returns zero/null for out-of-range keys; `remove()` nulls the slot but does not shrink.
- Dependencies: `Map2D`, `Vector`, `assert.h`.
- Integration role: fast direct-index storage where both keys are non-negative integer-like values.
- Risks: assumes `Key1_t`/`Key2_t` are comparable to zero and castable to `int`; no bounds protection against huge sparse indexes causing large vectors.
