# Research: sources/binutils-gdb/gprof/gprof.h

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/gprof.h`
Purpose: central shared header for `gprof`, combining BFD/sysdep setup, generated config, global options, style/debug enums, and common constants.

Important symbols: output-style flags, debug masks, `File_Format`, `UNIT`, default filenames (`a.out`, `gmon.out`, `gmon.sum`), and global option declarations. Also redefines `_` to `gettext` under NLS and undefines BFD package macros before including `gconfig.h`.

Dependencies/integration: included almost everywhere; establishes the global-state model the rest of the tool uses.

Risks/study notes: because it includes BFD headers first and config later, macro ordering is deliberate. Many modules depend on globals declared here rather than explicit parameters.
