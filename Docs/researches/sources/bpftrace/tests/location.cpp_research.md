# Research: sources/bpftrace/tests/location.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/location.cpp`
- Purpose: tests source-location formatting and extracted source context for diagnostics.
- Important symbols: `ast::SourceLocation`, `source_location()`, `source_context()`, and manually constructed `ast::Call` nodes with attached errors/warnings.
- Dependencies: `ast/location.h`, `ast/context.h`, `ast/ast.h`, `gtest`.
- Integration role: validates how parser/semantic diagnostics present file, line, column, and context snippets back to users.
- Risks/study notes: exact output format is part of the contract; the trailing-newline case covers a real regression (`issue 5073`) where logical end lines can exceed visible non-empty lines.
