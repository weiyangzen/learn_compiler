# Research: sources/binutils-gdb/gprofng/src/UserLabel.h

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/UserLabel.h`
- Purpose: declares the user-label object that carries name, comments, expression state, time bounds, and timing mode.
- Important symbols/config: `REL_TIME`, `ABS_TIME`, `CUR_TIME` enumerate time interpretation modes; public fields expose expression strings, timestamps, and start/stop flags; `last_id` provides monotonically increasing label IDs.
- Dependencies/integration: uses `timeval`, `Vector`, forward declarations for `Expression` and `StringBuilder`; header is small but state-rich, matching the session/query integration in `UserLabel.cc`.
- Risks/study notes: nearly all state is public, so callers can bypass `gen_expr()`/`register_user_label()` invariants; ownership of the public `char *` fields is manual.
