# Research: sources/binutils-gdb/bfd/dep-in.sed

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/dep-in.sed`
- Purpose: post-processes generated dependency output into BFD’s preferred makefile form.
- Important symbols/config: joins backslash-continued lines, rewrites source/include paths to `$(INCDIR)`/`$(srcdir)`, strips headers like `sysdep.h`, `libbfd.h`, `config.h`, host headers, and emits continued lines prefixed by `A`/`B`.
- Integration/risk/study: tightly coupled to BFD’s directory layout and generated dependency format; path renames or new required headers can be silently dropped by these substitutions.
