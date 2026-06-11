# Research: sources/bcc/src/cc/json_map_decl_visitor.cc

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/json_map_decl_visitor.cc`
Purpose: converts map key/value C types into JSON-like structural descriptions stored in `TableDesc`, likely for reflection/introspection. Important pieces are `BMapDeclVisitor`, `shouldSkipPadding()`, `genJSONForField()`, and `JsonMapTypesVisitor::Visit()`, which serializes builtin types, typedef/tag expansions, records/unions, array extents, bitfield widths, and synthetic padding fields when layout permits. Dependencies are Clang AST/type/layout APIs, LLVM string helpers, and `table_desc.h`/`MapTypesVisitor` from elsewhere. Integration role: plugs into table/type processing through `createJsonMapTypesVisitor()`, complementing the map discovery in the frontend by preserving ABI-relevant layout details. Risk: emitted format is ad hoc string JSON, pointer types are collapsed to `"unsigned long long"`, and padding synthesis depends on layout assumptions that intentionally skip unions, bitfields, and incomplete arrays.
