# Research: sources/binutils-gdb/config/lib-link.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/lib-link.m4`
Purpose: library search/link/rpath machinery used by gettext/iconv-style dependency discovery.

Important symbols/configuration: `AC_LIB_LINKFLAGS`, `AC_LIB_HAVE_LINKFLAGS`, `AC_LIB_RPATH`, `AC_LIB_LINKFLAGS_BODY`, `AC_LIB_APPENDTOVAR`; outputs `LIB*`, `LTLIB*`, `INC*`, `HAVE_LIB*`. Dependencies: `lib-prefix.m4`, `config.rpath`, discovered `LD`, libtool `.la` metadata, filesystem layout. Integration role: generic dependency resolution layer for non-libtool autoconf consumers. Risks/study notes: does breadth-first dependency expansion through `.la` `dependency_libs`; behavior is old-style and sensitive to `.la` contents and rpath policy.
