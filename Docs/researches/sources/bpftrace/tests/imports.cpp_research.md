# Research: sources/bpftrace/tests/imports.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/imports.cpp`
- Purpose: tests import resolution, implicit stdlib loading, security checks on import paths, and import path ordering.
- Important symbols: `ImportTest` temp-filesystem helpers, top-level `test()` that runs `ast::AllParsePasses({}, import_paths)`, and `Imports` state inspection via `imports.scripts.contains(...)`.
- Dependencies: `resolve_imports.h`, parse passes, `mocks.h`, `util::TempDir`/`TempFile`, `std::filesystem`, and `BPFtrace` config with `unstable_import` enabled.
- Integration role: exercises the source-loading layer that expands `import "..."` and implicit stdlib dependencies before later semantic passes run.
- Risks/study notes: tests document precedence rules where filesystem `stdlib/` overrides embedded stdlib; recursive imports reject world-writable directories; comments call out a known heuristic weakness where stdlib macro auto-importing does not check argument count.
