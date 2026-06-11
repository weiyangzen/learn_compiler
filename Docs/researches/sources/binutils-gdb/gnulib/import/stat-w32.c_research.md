# Research: sources/binutils-gdb/gnulib/import/stat-w32.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/stat-w32.c`
Purpose: core native-Windows implementation for filling `struct stat` from a `HANDLE`, including type, inode/device, link count, size, permissions approximation, and timestamps. Important symbols/config: `_gl_fstat_by_handle`, FILETIME conversion helpers, optional runtime lookup of `GetFileInformationByHandleEx`/`GetFinalPathNameByHandle`, `_GL_WINDOWS_STAT_INODES`, `_GL_WINDOWS_STAT_TIMESPEC`, and executable-bit inference from file suffixes. Integration role: backend for Windows `stat`/`fstat` replacements; risks/study notes: it approximates POSIX metadata from Windows APIs, falls back depending on filesystem/API support, and executable detection is heuristic.
