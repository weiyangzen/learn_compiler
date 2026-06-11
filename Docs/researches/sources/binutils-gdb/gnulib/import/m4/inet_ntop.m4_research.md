# Research: sources/binutils-gdb/gnulib/import/m4/inet_ntop.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/inet_ntop.m4`
Purpose: finds a usable `inet_ntop`, accounting for unusual library placement and Windows ABI incompatibility. Important outputs are `HAVE_INET_NTOP`, `REPLACE_INET_NTOP`, `HAVE_DECL_INET_NTOP`, `INET_NTOP_LIB`; dependencies include arpa/inet defaults, `gl_USE_SYSTEM_EXTENSIONS`, `AC_C_RESTRICT`, winsock header prep, `AC_SEARCH_LIBS`, and declaration checks. Integration role: selects `lib/inet_ntop.c` and its link flags. Risks/study notes: native Windows is always treated as needing replacement because the calling convention is non-POSIX, even if the symbol exists.
