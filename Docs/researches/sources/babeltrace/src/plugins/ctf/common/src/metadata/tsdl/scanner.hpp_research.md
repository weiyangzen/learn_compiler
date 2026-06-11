# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/scanner.hpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/scanner.hpp`
Declares the scanner-side state object `ctf_scanner`, containing a logger, flex scanner handle, AST pointer, lexical scopes, and an `objstack` arena. Important symbols are `ctf_scanner_alloc()`, `ctf_scanner_free()`, `ctf_scanner_append_ast()`, `is_type()`, and the nested `ctf_scanner_scope` with a `GHashTable *classes` for scope-aware type lookup. Integration role is the parser frontend between decoded metadata text and AST/legacy IR generation; risk/study point is that scanner state mixes parser lifetime, AST ownership, and custom arena allocation in one mutable object.
