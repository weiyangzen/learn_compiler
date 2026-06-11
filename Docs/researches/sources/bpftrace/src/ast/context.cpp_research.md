# Research: sources/bpftrace/src/ast/context.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/context.cpp`
Purpose: implement AST source storage, source slicing, metadata extraction, and context lifecycle. Important behavior: `ASTSource` splits original contents into lines with trailing-newline fixup, `ASTSource::read()` reconstructs substrings by location, `MetadataIndex::all/before()` drain comments/vspace, and `ASTContext::clear()` resets nodes/diagnostics but preserves source. Dependencies/integration: backs diagnostics, pretty-printing, and reparsing workflows. Risks/study notes: `ASTSource::read()` line-join logic is sensitive to off-by-one location semantics; `MetadataIndex::before()` mutates the index while iterating, so consumers should treat it as a destructive slice.
