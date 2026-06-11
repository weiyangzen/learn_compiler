# Research: sources/binutils-gdb/gdb/blockframe.c

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/blockframe.c`
- Purpose: bridges frames, PCs, functions, and blocks; also implements cached “find partial function” lookup.
- Important symbols: `get_frame_block`, `get_pc_function_start`, `get_frame_function`, `find_symbol_for_pc[_sect][_maybe_inline]`, `find_pc_partial_function_sym`, `find_function_entry_range_from_pc`, `block_innermost_frame`, and the `cache_pc_function_*` globals.
- Dependencies: frame/inferior/regcache layers, block and symtab lookups, minimal symbols, overlays, and inline-frame helpers.
- Integration role: the runtime-facing companion to `block.c`, used when the debugger needs current-function/block context from execution state.
- Risks: cache validity depends on `clear_pc_function_cache`; cache keys include mapped PC and section, which is necessary for overlays but easy to misuse conceptually; non-contiguous functions cache only the specific range containing the queried PC.
- Study notes: `get_frame_block` adjusts for inline frames via `frame_inlined_callees`, so “current block” is not just a raw `block_for_pc` result.
