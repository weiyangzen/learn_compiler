# Research: sources/binutils-gdb/binutils/wrstabs.c

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/wrstabs.c`
Purpose: backend that emits stabs debugging info in sections form from the generic `debug_write` callback API. Key symbols/config: string hash table support, `stab_type_stack`, `stab_type_cache`, `stab_write_handle`, large callback set `stab_*`, `stab_fns`, and `write_stabs_in_sections_debugging_info`. Integration/deps: depends on BFD hashing/output primitives, `debug.h`/`budbg.h`, and a.out stab constants; it converts abstract debug events into stab strings and symbols. Risks/study: the encoder is very stateful and string-assembled, with several fixed-size/32-bit assumptions (for example `STAB_SYMBOL_SIZE` and pointer-size hardcoding); `stab_int_type` visibly appears to select signed vs unsigned caches in reverse, which is worth checking against expected output.
