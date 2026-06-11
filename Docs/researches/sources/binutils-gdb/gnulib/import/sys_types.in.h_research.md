# Research: sources/binutils-gdb/gnulib/import/sys_types.in.h

Source group: `group-000427-d99e967463ee`
Grouped report: `Docs/researches/groups/group-000427-d99e967463ee_research.md`

## `sources/binutils-gdb/gnulib/import/sys_types.in.h`
- Purpose: wrapper for `<sys/types.h>` that mainly adjusts Windows scalar types used by gnulib.
- Important symbols/configuration: `@WINDOWS_64_BIT_OFF_T@`, `@WINDOWS_STAT_INODES@`; may redefine `off_t`, `dev_t`, and `ino_t`.
- Dependencies/integration: uses `include_next` with a special mingw `__need_*` escape hatch; includes `<stddef.h>` on Windows for `size_t`.
- Risks/study notes: type overrides here propagate into many other headers and are ABI-relevant; the experimental `WINDOWS_STAT_INODES == 2` branch introduces a struct-based `ino_t`, which is especially intrusive.
