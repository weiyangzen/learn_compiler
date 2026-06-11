# Research: sources/bpftrace/src/ast/diagnostic.h

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/ast/diagnostic.h`
Purpose: in-memory representation of diagnostics and collections thereof. Important symbols: `Diagnostic` with severity/message/hints/location, stream-style `operator<<`, `addHint`, `addContext`; `Diagnostics` with `addError/addWarning`, `ok`, `error_count`, `emit`, and `add(Diagnostics&&)`. Dependencies/integration: used by `Node::addError/addWarning` and throughout parser/passes. Risks/study notes: diagnostics are heap-allocated to keep returned references stable; after `clear()`, vectors remain allocated, which is fine for reuse but relevant to long-lived contexts.
