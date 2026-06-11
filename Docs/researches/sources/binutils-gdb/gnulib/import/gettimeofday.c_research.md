# Research: sources/binutils-gdb/gnulib/import/gettimeofday.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/gettimeofday.c`
Purpose: replacement `gettimeofday`, mainly for Windows and for buggy libc implementations. Windows code chooses the most precise available file-time API.

Important symbols: `gettimeofday`, `GetSystemTimePreciseAsFileTimeFunc`, `FILETIME` conversion logic. Non-Windows path either forwards to native `gettimeofday` or falls back to `time()` if explicitly allowed.

Dependencies: `<sys/time.h>`, `<time.h>`, Windows `kernel32` APIs. Integration role is a portability time-source shim.

Risks/study notes: Windows precision varies drastically depending on whether `GetSystemTimePreciseAsFileTime` is available. The fallback `time()` path is only intended when the build explicitly accepts 1-second resolution.
