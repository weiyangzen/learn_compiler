# Research: sources/bpftrace/src/ast/passes/import_scripts.cpp

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/import_scripts.cpp`
- Purpose: merges already-resolved imported script ASTs into the current root AST.
- Important symbols: `import_ast()` clones imported C statements, map decls, functions, macros, and probes; it reverses `root->probes` before and after append so imports preserve a partial ordering where imported probes initialize earlier.
- Dependencies/integration: depends on `Imports` from the resolve-imports stage and the AST `clone()` helper. Two passes split import timing by `obj.internal`.
- Risks/study notes: only probe ordering gets special treatment; other declarations are simple append operations, so name collisions/shadowing behavior is delegated to later resolution. Diagnostics from imported ASTs are moved into the main AST.
