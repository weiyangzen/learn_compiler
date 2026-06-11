# Research: sources/binutils-gdb/gdb/python/py-record-btrace.h

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-record-btrace.h`
- Purpose: declares the btrace-specific Python record API used by `py-record.c` and other record bindings.
- Important symbols: prototypes for record-level accessors (`recpy_bt_method`, `recpy_bt_format`, history/begin/end/replay/goto/clear) and element-level accessors for instructions, function segments, and auxiliary data.
- Dependencies: only `python-internal.h` here, but semantically tied to `recpy_*` types from `py-record.h`.
- Integration role: separates generic record object dispatch from the btrace implementation file.
- Risks: comments and names are mostly aligned, but header correctness is critical because `py-record.c` dispatches through these declarations without extra abstraction.
- Study notes: this header exposes no structures, only the per-method surface.
