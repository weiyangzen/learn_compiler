# Research: sources/binutils-gdb/gprofng/src/Expression.h

Source group: `group-000468-36e6591ee5a6`
Grouped report: `Docs/researches/groups/group-000468-36e6591ee5a6_research.md`

## `sources/binutils-gdb/gprofng/src/Expression.h`
- Purpose: compact AST definition for the expression system, including evaluation context, opcode set, and partial-evaluation entrypoints.
- Important symbols/config: `OpCode` covers arithmetic, boolean, set-membership, ternary, property lookup, function/file/java selectors, property existence, and library-aware set operations. `FuncCode` and `JavaCode` parameterize `OP_FUNC` and `OP_JAVA`.
- Dependencies/integration: forward-declares `Experiment`, `DataView`, `DbeView`, and `Histable`; runtime behavior depends on those concrete types being supplied through `Context`. `eval()`, `passes()`, and `pEval()` are the externally relevant API.
- Risks: expression nodes own child pointers manually, and the internal `Value` chain couples AST structure to evaluation results. Because the API exposes only success-as-value (`eval`) and permissive filtering (`passes`), callers need to know unresolved expressions are not necessarily treated as failures.
- Study notes: the class is intentionally minimal in the header; almost all semantics live in `Expression.cc`. The header is mainly useful for understanding AST shape and which operations the parser can emit.
