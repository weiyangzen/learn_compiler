# Research: sources/binutils-gdb/gnulib/import/stdio-read.c

Source group: `group-000426-054907683834`
Grouped report: `Docs/researches/groups/group-000426-054907683834_research.md`

## `sources/binutils-gdb/gnulib/import/stdio-read.c`
Purpose: Windows-only replacement layer for stdio read-side functions so nonblocking pipes behave more like POSIX. The key symbol is `CALL_WITH_ERRNO_FIX`, which re-runs the wrapped stdio call, inspects `GetLastError()`, `ferror(stream)`, `fileno(stream)`, `_get_osfhandle`, `GetFileType`, and `GetNamedPipeHandleStateA`, then rewrites `errno` from `EINVAL` to `EAGAIN` for empty nonblocking pipes. Dependencies are `config.h`, `<stdio.h>`, Windows headers, and gnulib feature macros such as `GNULIB_NONBLOCKING`, `GNULIB_SCANF`, `GNULIB_VFSCANF`, and `GNULIB_MSVC_NOTHROW`; integration role is the implementation behind `stdio.in.h`’s `rpl_*` declarations. Risks: only native Windows is handled here, behavior depends on `ferror()` state and pipe-type detection, and wrapper recursion is avoided via `#undef` tricks that must stay in sync with header macro renames. Study notes: the exported surface is `scanf`/`fscanf`/`vscanf`/`vfscanf`, `getchar`, `fgetc`, `fgets`, and `fread`; `gets` is intentionally left unfixed.
