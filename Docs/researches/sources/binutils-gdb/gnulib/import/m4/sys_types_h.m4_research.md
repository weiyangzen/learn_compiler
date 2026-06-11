# Research: sources/binutils-gdb/gnulib/import/m4/sys_types_h.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/sys_types_h.m4`
Sets up `<sys/types.h>` handling plus a compatibility override for `AC_HEADER_MAJOR`. `gl_SYS_TYPES_H` defines `_USE_STD_STAT` on VMS, ensures `pid_t`, `mode_t`, `off_t`, and optional Windows inode/stat types are handled, while the local `AC_HEADER_MAJOR` redefinition patches broken Autoconf quoting/behavior in older releases. Study note: this file is mostly about foundational typedef normalization, not function replacement.
