# Research: sources/binutils-gdb/gdbsupport/search.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/search.cc`
Purpose: simple host-side target memory search over a callback-based memory reader.

Key symbols: `simple_search_memory`, `SEARCH_CHUNK_SIZE`, overlap buffer sized as `chunk + pattern_len - 1`, `memmem` search, warning/error returns `1` found / `0` not found / `-1` read failure.

Dependencies/integration: depends on `search.h`, `byte-vector.h`, formatting helpers like `pulongest` and `hex_string`.

Risks/study notes: overlap copy preserves matches spanning chunk boundaries; search aborts on first unreadable chunk instead of skipping gaps; `pattern_len` must be nonzero for the loop logic to make sense, but that is not asserted here.
