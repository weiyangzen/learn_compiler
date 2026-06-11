# Research: sources/binutils-gdb/binutils/unwind-ia64.h

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/unwind-ia64.h`
Purpose: public header for the IA-64 unwind decoder. Key symbols: header-field macros `UNW_VER`, `UNW_FLAG_*`, `UNW_LENGTH`, and `extern const unsigned char *unw_decode(...)`. Integration/deps: pulls in `elf/ia64.h` and `ansidecl.h`, and forms the small shared API surface for `unwind-ia64.c`. Risks/study: constants assume the IA-64 unwind-header bit layout directly, so callers must provide correctly sized 64-bit values.
