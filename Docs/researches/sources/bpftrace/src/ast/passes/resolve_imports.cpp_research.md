# Research: sources/bpftrace/src/ast/passes/resolve_imports.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/resolve_imports.cpp`
- Purpose: resolves root imports, statement imports, recursive `.bt` imports, stdlib-on-demand imports, and non-`.bt` support objects/headers/C sources.
- Important symbols: `Imports::import_any()/import_stdlib()`, `ResolveRootImports`, `ResolveStdlibMacroImports`, `ResolveStatementImports`, `check_permissions()`, `import_bt_file()`, `import_script()`, `import_c()`, `import_object()`.
- Dependencies/integration: uses filesystem APIs, `PassManager` + parse pass for imported scripts, embedded `Stdlib`, macro-name-to-file mapping, and returns `Imports` state for later passes.
- Risks/study notes: imports from globally writable directories are refused or skipped; imported `.bt` scripts cannot contain non-empty `config`; stdlib override behavior is subtle (`import "stdlib"` from filesystem suppresses later embedded stdlib `.bt` conditional imports except `stdlib/internal.bt`).
