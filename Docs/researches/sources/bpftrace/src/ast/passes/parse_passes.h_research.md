# Research: sources/bpftrace/src/ast/passes/parse_passes.h

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/parse_passes.h`
- Purpose: defines the canonical parser-pass pipeline order in `AllParsePasses()`.
- Important symbols/configuration: ordered `Pass` construction, optional `extra_flags`, `import_paths`, and `debug`.
- Integration role: this file is the orchestration point; order matters heavily, e.g. imports before loop/macro passes, map sugar after C macro expansion, named params after map sugar, statement imports last.
- Risks/study notes: comments document subtle policy choices, especially external/internal import timing and why `ResolveStatementImports` must run after macro expansion.
