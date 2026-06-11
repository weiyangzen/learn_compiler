# Research: sources/bpftrace/src/ast/passes/printer.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/printer.cpp`
- Purpose: pretty-printer/formatter for the AST, including comments/metadata preservation, width-aware layout, and debug-mode type annotations.
- Important symbols: internal `Buffer`, `Line`, `Text`, `Comment`, `Formatter` visit overloads for most AST node types, `is_primitive()`, `format_list()`, and `operator<<`.
- Dependencies/integration: consumes `MetadataIndex`, optional `TypeMap`, AST node APIs, and helpers like `typestr()`, `opstr()`, `util::rtrim`; supports `Minimal`, `Full`, and `Debug` output modes.
- Risks/study notes: formatting logic is semantic in places (e.g. compact ternary vs full `if`, attachpoint raw string preservation, skipping macros outside `Full` mode); width heuristics attempt aesthetic partitioning rather than deterministic minimal lines, so formatting changes may be nontrivial to reason about.
