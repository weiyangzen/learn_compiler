# Research: sources/binutils-gdb/gprofng/src/UserLabel.cc

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/UserLabel.cc`
- Purpose: manages user-defined labels/time windows, builds query expressions for them, and registers/merges them into the session.
- Important symbols/config: `gen_expr()` synthesizes `TSTAMP` predicates and optionally ORs them with an existing expression; `register_user_label()` scopes labels to `EXPGRID==groupId`, merges duplicate names, and reparses the resulting expression through `dbeSession`; `dump()` formats label state for debugging.
- Dependencies/integration: depends on `DbeSession`, `Expression`, `StringBuilder`, and session label storage; this ties user-facing annotations back into the query engine.
- Risks/study notes: the file mixes `free()` and `delete` on string buffers created by `dbe_sprintf()`/`StringBuilder::toString()`, which is a likely allocator mismatch; declared helper `gen_time_expr()` is not defined in the visible snippet; merging is name-based and destructive.
