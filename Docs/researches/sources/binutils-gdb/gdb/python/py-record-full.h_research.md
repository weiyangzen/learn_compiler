# Research: sources/binutils-gdb/gdb/python/py-record-full.h

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-record-full.h`
- Purpose: header for the tiny full-recording Python adapter.
- Important symbols: declarations for `recpy_full_method` and `recpy_full_format`.
- Dependencies: `python-internal.h`.
- Integration role: lets `py-record.c` compile generic dispatch against the full-recording backend.
- Risks: none beyond interface drift; surface is extremely small.
- Study notes: parameter names use `void *value` instead of `closure`, but signatures match normal Python getset callbacks.
