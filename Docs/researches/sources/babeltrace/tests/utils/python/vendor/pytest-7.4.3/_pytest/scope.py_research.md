# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/scope.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/scope.py`
- Purpose: canonical fixture scope enum and ordering utilities.
- Important symbols: `Scope` enum values `Function`, `Class`, `Module`, `Package`, `Session`; methods `next_lower()`, `next_higher()`, `from_user()`; exported `HIGH_SCOPES`.
- Dependencies: minimal module by design; only imports `fail` lazily in `from_user()`.
- Integration role: shared scope model used across fixtures/setup code to avoid circular imports.
- Risks: scope ordering is encoded by enum declaration order, so reordering values would be behavior-changing.
- Study notes: `from_user()` is deliberately user-facing and converts invalid scope names into pytest failures instead of raw `ValueError`.
