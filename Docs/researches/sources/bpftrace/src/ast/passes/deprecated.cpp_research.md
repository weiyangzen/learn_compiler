# Research: sources/bpftrace/src/ast/passes/deprecated.cpp

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/deprecated.cpp`
- Purpose: central deprecation diagnostics for language builtins/calls/control-flow features.
- Important symbols: `DeprecatedName` models old/new names and version windows; `check()` emits warnings or errors; current tables only mark `sarg*` as deleted and warn that `while` loops are deprecated; `DEPRECATED_CALLS` is presently empty.
- Dependencies/integration: pure AST visitor pass; diagnostics are attached directly to offending nodes.
- Risks/study notes: this is policy-by-table. Adding deprecations is straightforward, but coverage is only as good as the hardcoded lists. The `while` warning is semantic guidance tied to verifier-boundedness, not a parser restriction.
