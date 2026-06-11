# Research: sources/binutils-gdb/gprofng/src/FilterExp.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/FilterExp.h`
- Purpose: thin wrapper binding an `Expression` to an `Expression::Context` plus a `noParFilter` flag.
- Important API: `passes()` delegates to `expr->passes(ctx)` with null-expression treated as pass-all; `put()` updates context from a `DataView` and event id.
- Dependencies: `Expression` and its nested `Context`, plus `DataView`.
- Integration role: likely a per-filter execution unit for event filtering without duplicating context setup.
- Risks/study notes: destructor deletes only `ctx`, not `expr`; ownership is intentionally asymmetric and callers must manage expression lifetime.
