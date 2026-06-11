# Research: sources/bpftrace/src/ast/passes/deprecated.h

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/deprecated.h`
- Purpose: public declaration for the deprecation pass.
- Important symbols: `CreateDeprecatedPass()`.
- Dependencies/integration: pass-manager surface only.
- Risks/study notes: no local logic; all behavior lives in the implementation tables and visitor.
