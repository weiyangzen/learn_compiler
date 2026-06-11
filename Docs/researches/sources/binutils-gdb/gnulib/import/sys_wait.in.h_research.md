# Research: sources/binutils-gdb/gnulib/import/sys_wait.in.h

Source group: `group-000427-d99e967463ee`
Grouped report: `Docs/researches/groups/group-000427-d99e967463ee_research.md`

## `sources/binutils-gdb/gnulib/import/sys_wait.in.h`
- Purpose: POSIX-like wrapper for `<sys/wait.h>` that supplies status macros and `waitpid` declarations, including Windows emulation behavior.
- Important symbols/configuration: fallback definitions for `WIF*`, `WTERMSIG`, `WEXITSTATUS`, `WCOREDUMP`; `@GNULIB_WAITPID@` controls `waitpid` declaration.
- Dependencies/integration: includes `<sys/types.h>` always and `<signal.h>` on native Windows for `SIGTERM`.
- Risks/study notes: Windows semantics are intentionally approximate, with exit code `3` treated as signal termination; callers expecting Unix-grade wait status encoding should treat that branch cautiously.
