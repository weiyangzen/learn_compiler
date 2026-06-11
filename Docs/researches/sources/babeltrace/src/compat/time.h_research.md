# Research: sources/babeltrace/src/compat/time.h

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/compat/time.h`
- Purpose: portable wrappers for `gmtime_r()` and `localtime_r()`.
- Important symbols/configuration: MinGW path copies from thread-safe Windows `gmtime()`/`localtime()` storage into caller buffers; non-Windows path simply forwards to POSIX `_r` functions.
- Dependencies/integration: used where code wants `_r` APIs uniformly.
- Risks/study notes: Windows wrapper assumes the CRT’s per-thread static storage behavior described in the comment.
