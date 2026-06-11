# Research: sources/binutils-gdb/include/libiberty.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/libiberty.h`
Purpose: the main public utility header for libiberty, spanning portability wrappers, memory allocation, argv/path/tempfile/process helpers, hashing/string helpers, and subprocess execution APIs. Important symbols/configuration: unlocked stdio helpers; argv builders; path functions like `lbasename`, `ldirname`, `lrealpath`; safe allocators `xmalloc`/`xrealloc`/`xcalloc`/`xstrdup`; concatenation helpers and allocation macros (`XNEW`, `XCNEWVEC`, `ACONCAT`, `ASTRDUP`); `pex_*` process-pipeline interface and legacy `pexecute`/`pwait`; assorted fallback declarations gated by `HAVE_DECL_*`; `MAX_ALLOCA_SIZE`; alloca selection logic. Dependencies: `ansidecl.h`, standard C headers, and many autoconf feature macros. Integration role: central portability substrate reused throughout GNU toolchain code. Risks/study notes: this header is huge and macro-heavy, so namespace collisions and behavior changes via configure macros are common; some macros evaluate arguments multiple times (`ACONCAT`), and alloca-based helpers have stack-usage implications.
