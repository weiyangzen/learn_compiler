# Research: sources/elfutils/libdw/dwarf_error.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_error.c`
- Purpose: thread-local error storage and error-message mapping for libdw.
- Important symbols: `global_error` (`__thread`), `dwarf_errno`, `__libdw_seterrno`, `dwarf_errmsg`, `errmsgs[]`.
- Dependencies: `libdwP.h`, translation macros `N_`/`_`.
- Integration role: global error channel used by essentially every failing helper in this subset.
- Risks: `dwarf_errno()` clears the thread-local error on read; negative `dwarf_errmsg` handling is somewhat nonstandard (`-1` means “last error”).
- Study notes: the message table documents the library’s visible error taxonomy, including newer cases like missing `.debug_addr`/`.debug_str_offsets`.
