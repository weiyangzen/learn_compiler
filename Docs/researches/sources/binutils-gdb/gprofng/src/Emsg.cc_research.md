# Research: sources/binutils-gdb/gprofng/src/Emsg.cc

Source group: `group-000467-b6b28dd2377f`
Grouped report: `Docs/researches/groups/group-000467-b6b28dd2377f_research.md`

## `sources/binutils-gdb/gprofng/src/Emsg.cc`
- Purpose: message construction and queue management for experiment/collector diagnostics, including translation from numeric message codes to formatted human-readable text.
- Important symbols/configuration: `Emsg` has three constructors: raw i18n text, `StringBuilder`, or `(warn, flavor, param)` with a very large `switch` mapping `COL_ERROR_*`, `COL_WARN_*`, and `COL_COMMENT_*` constants into text. `DbeMessages::append_msg()` is a printf-style variadic front door.
- Dependencies: project utilities `xstrdup`, `dbe_strdup`, `dbe_sprintf`, `Dprintf`, `Vector`, and `StringBuilder`; message numeric constants from `Emsgnum.h`.
- Integration role: shared diagnostics substrate. `Elf` inherits `DbeMessages`, so ELF parsing warnings/errors are accumulated with the same mechanism as collector/parser/archive messages.
- Risks: switch tables in `Emsg::Emsg(w,f,param)` must stay synchronized with `Emsgnum.h`; `appendqueue()` relinks another queue’s nodes without clearing the donor queue, so callers must follow the `mark_clear()` protocol to avoid double deletion; `append_msg()` casts `vsnprintf` length into `size_t`, so a negative return would misbehave.
- Study notes: deduplication exists only in `Emsgqueue::append(Cmsg_warn,char*)`, not in `DbeMessages::append_msg()`; debug logging prints `"Warning: ..."` for every appended message regardless of severity.
