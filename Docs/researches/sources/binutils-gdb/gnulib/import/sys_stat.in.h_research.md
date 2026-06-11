# Research: sources/binutils-gdb/gnulib/import/sys_stat.in.h

Source group: `group-000427-d99e967463ee`
Grouped report: `Docs/researches/groups/group-000427-d99e967463ee_research.md`

## `sources/binutils-gdb/gnulib/import/sys_stat.in.h`
- Purpose: portability wrapper for `<sys/stat.h>` that fills missing macros, types, and function declarations and can override `struct stat` on Windows.
- Important symbols/configuration: large set of feature toggles such as `@GNULIB_OVERRIDES_STRUCT_STAT@`, `@WINDOWS_64_BIT_ST_SIZE@`, `@WINDOWS_STAT_TIMESPEC@`, plus many `@GNULIB_*@` syscall controls.
- Dependencies/integration: includes `<sys/types.h>` and `<time.h>` early; may include `<unistd.h>`, `<io.h>`, `<direct.h>` to pick up platform declarations before macro redirection.
- Risks/study notes: this is one of the highest ABI-risk headers in the set because it can redefine `stat`, `fstat`, `lstat`, and even `struct stat`; generated macros must match the target CRT exactly or binary incompatibilities follow.
