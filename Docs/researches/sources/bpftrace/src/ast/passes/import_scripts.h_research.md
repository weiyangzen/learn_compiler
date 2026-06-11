# Research: sources/bpftrace/src/ast/passes/import_scripts.h

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/import_scripts.h`
- Purpose: declares the two script-import passes.
- Important symbols: `CreateImportInternalScriptsPass()` and `CreateImportExternalScriptsPass()`.
- Dependencies/integration: explicitly depends on the prior `Imports` state from resolve-imports.
- Risks/study notes: ordering between the internal and external variants matters to the final merged AST but is not encoded here.
