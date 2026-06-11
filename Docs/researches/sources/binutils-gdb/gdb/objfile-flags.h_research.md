# Research: sources/binutils-gdb/gdb/objfile-flags.h

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/objfile-flags.h`
Purpose: centralizes `objfile` flag bits to avoid circular header dependencies. Important symbols/configuration: `enum objfile_flag` values such as `OBJF_SHARED`, `OBJF_READNOW`, `OBJF_USERLOADED`, `OBJF_MAINLINE`, `OBJF_NOT_FILENAME`, `OBJF_READNEVER`, plus `DEF_ENUM_FLAGS_TYPE` alias `objfile_flags`. Dependencies/integration: included by `objfiles.h` and any code that needs policy bits for symbol loading, solib handling, and objfile lifecycle decisions. Risks/study notes: bit positions are ABI-like internal contracts across the GDB codebase; comments explain semantics that callers rely on.
