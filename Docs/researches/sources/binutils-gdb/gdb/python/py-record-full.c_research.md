# Research: sources/binutils-gdb/gdb/python/py-record-full.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-record-full.c`
- Purpose: minimal Python adapter for the “full” recording method.
- Important symbols: `recpy_full_method` and `recpy_full_format` both return constant Python strings `"full"`.
- Dependencies: only `py-record-full.h`.
- Integration role: supplies the generic record dispatcher with method/format strings for full recording, but no history/navigation support.
- Risks: feature surface is intentionally tiny; generic dispatch in `py-record.c` raises `NotImplementedError` for most operations when method is `RECORD_METHOD_FULL`.
- Study notes: the file comments still say “btrace instruction history”, which looks like copied boilerplate rather than behavior.
