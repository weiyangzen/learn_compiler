# Research: sources/bcc/src/cc/table_desc.h

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/table_desc.h`
- Purpose: runtime descriptor for a BPF table/map plus visitor hook for map type metadata.
- Important symbols: `TableDesc` with owned `FileDesc`, map dimensions, key/leaf descriptors, scanf/snprintf callbacks, `is_shared`, `is_extern`; `MapTypesVisitor`; `createJsonMapTypesVisitor()`.
- Dependencies/config: depends on `bcc_exception.h`, `file_desc.h`, and Clang AST types for visitor callbacks.
- Integration role: central record carried through storage layers and user-facing table reflection/parsing.
- Risks: copy is intentionally restricted because FD ownership matters; `dup()` semantics are explicit. Callback fields make the descriptor both metadata and executable formatting logic.
