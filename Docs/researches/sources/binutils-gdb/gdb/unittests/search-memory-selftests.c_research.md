# Research: sources/binutils-gdb/gdb/unittests/search-memory-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/search-memory-selftests.c`
- Purpose: tests `simple_search_memory` across chunk boundaries and a regression case from PR gdb/17756.
- Important symbols: `SEARCH_CHUNK_SIZE`, `simple_search_memory`, local `read_memory` callbacks, `read_fully`, `read_off_end`.
- Dependencies: `gdbsupport/search.h`, `std::vector`, `memcpy`.
- Integration role: validates chunked search logic used against abstract memory readers, including not reading past bounds and correctly finding patterns spanning large ranges.
- Risks/study notes: the callback contract is key: the helper assumes a boolean-returning reader over arbitrary addresses, so correctness depends on search-window calculations rather than raw memory access.
