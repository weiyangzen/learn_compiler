# Research: sources/bpftrace/src/functions.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/functions.h`
- Purpose: declares function metadata classes `Param`, `Function`, and `FunctionRegistry`.
- Important symbols: `Function::Origin` distinguishes builtin/script/external; `FunctionRegistry::FqName` plus `HashFqName` key functions by optional namespace.
- Dependencies: AST headers for diagnostics, `types.h`, `util/hash.h`.
- Integration role: type-level representation of callable APIs; storage keeps owning `unique_ptr<Function>` plus reference-wrapper index for lookup stability.
- Risks: registry is name-based only, so signatures do not participate in uniqueness beyond the builtin exception policy.
- Study notes: `FqName::str()` exists but is unused in the visible implementation; likely useful for diagnostics elsewhere.
