# Research: sources/binutils-gdb/gnulib/import/m4/largefile.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/largefile.m4`
Purpose: backports/fixes large-file support logic, including `_FILE_OFFSET_BITS`, `_LARGE_FILES`, `_LARGEFILE_SOURCE`, and Windows-specific 64-bit `off_t` / `st_size` checks. Important macros are `gl_SET_LARGEFILE_SOURCE`, overridden `AC_SYS_LARGEFILE`, and `gl_LARGEFILE`; outputs include compiler flag tweaks plus `WINDOWS_64_BIT_OFF_T` and `WINDOWS_64_BIT_ST_SIZE`. Integration role: early build-wide ABI configuration affecting file offsets, inode sizes, and generated wrappers. Risks/study notes: this is one of the most ABI-sensitive files; misconfiguration here would cascade into struct layout and syscall-wrapper mismatches.
