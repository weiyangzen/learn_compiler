# Research: sources/bpftrace/src/ast/location.cpp

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/location.cpp`
- Purpose: implements formatting, merging, ordering, and source-context extraction for AST source locations.
- Important symbols/config: `SourceLocation::source_location()` formats `file:line:col-col` or `file:start-end`; `source_context()` returns either full multi-line context or a single-line plus highlight marker line with tab expansion; `operator+` merges two locations conservatively; `Location operator+` creates chained “expanded from” context.
- Dependencies: `ASTSource` contents via `source_->filename` and `source_->lines_`; `LocationChain` from `location.h`.
- Integration role: this powers diagnostics and macro/expansion provenance. The ordering operators are used to find “first reasonable matching node” by preferring smaller spans when starts match.
- Risks: assumes line indices remain valid against `source_->lines_`; context rendering expands tabs to 4 spaces, which is a formatting policy baked into diagnostics; `operator+` asserts shared source consistency once both sides have sources.
- Study notes: the ordering semantics are nontrivial and matter for metadata attachment; `Location + expansion` does not merge spans, it wraps existing location history.
