# Research: sources/binutils-gdb/gnulib/import/filenamecat.h

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/filenamecat.h`
Purpose: declarations for file-name concatenation helpers. It exposes optional `file_name_concat` and always `mfile_name_concat`.

Important symbols: `GNULIB_FILENAMECAT`, `_GL_ATTRIBUTE_MALLOC`, `_GL_ATTRIBUTE_DEALLOC_FREE`, `_GL_ATTRIBUTE_RETURNS_NONNULL`. The attribute set communicates ownership/nonnull expectations to callers and the compiler.

Dependencies: `<stdlib.h>` and gnulib attribute macros from prior includes. Integration role is API surface for the implementation in `filenamecat-lgpl.c`.

Risks/study notes: `file_name_concat` is gated by `GNULIB_FILENAMECAT`; `mfile_name_concat` is the baseline LGPL entrypoint. Return values still can be `NULL` on allocation failure despite attributes on only one declaration.
