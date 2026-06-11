# Research: sources/binutils-gdb/gnulib/import/strnlen1.c

Source group: `group-000427-d99e967463ee`
Grouped report: `Docs/researches/groups/group-000427-d99e967463ee_research.md`

## `sources/binutils-gdb/gnulib/import/strnlen1.c`
- Purpose: implements `strnlen1`, which returns the scanned string length including the terminating NUL, capped by `maxlen`.
- Important symbols/configuration: public API from `"strnlen1.h"`; returns `end - string + 1` when `memchr` finds `'\0'`.
- Dependencies/integration: companion to `strnlen`; useful for code that needs serialized string size including terminator.
- Risks/study notes: unlike `strnlen`, return value can equal `maxlen` both when truncated and when the terminator is exactly at the end of the scan window, so callers must understand that ambiguity.
