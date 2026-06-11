# Research: sources/binutils-gdb/gnulib/import/dirent-private.h

Source group: `group-000419-f80d3b759cd8`
Grouped report: `Docs/researches/groups/group-000419-f80d3b759cd8_research.md`

## `sources/binutils-gdb/gnulib/import/dirent-private.h`
Purpose: private Windows definition backing gnulib’s synthetic `DIR`. The `struct gl_directory` stores status, `HANDLE current`, a `WIN32_FIND_DATAA` entry, and a flexible trailing path mask buffer. Integration role is internal storage for fallback `opendir`/`readdir`/`closedir` implementations on native Windows. Risk: layout is ABI-relevant inside gnulib and assumes ANSI Win32 find data even if `UNICODE` is defined.
