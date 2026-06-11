# Research: sources/bpftrace/src/ast/diagnostic.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/diagnostic.cpp`
Purpose: render diagnostics with source-context-rich formatting. Important behavior: `Diagnostic::addContext()` attaches secondary locations; `Diagnostics::emit()` orders errors before warnings; emission builds direct messages, nested contexts, parent-location chains, and hint lines via logging macros. Dependencies/integration: depends on `Location` chains and `log.h`; this is the default human-facing error/warning formatter. Risks/study notes: formatting is stream/log-macro driven rather than structured, so tests matching exact output would be brittle, matching the comment in the header.
