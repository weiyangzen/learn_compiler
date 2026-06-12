# Research: sources/gcc/gcc/rust/ast/rust-collect-lang-items.h

## Purpose
`rust-collect-lang-items.h` declares the AST visitor responsible for collecting lang items before lowering. It defines the pass boundary and identifies which AST constructs are treated as possible lang-item carriers in this stage of the frontend.

## Important APIs/Data Structures
The main type is `AST::CollectLangItems`, a subclass of `DefaultASTVisitor`. Its public API is small: the constructor acquires `Analysis::Mappings::get()`, and `go(AST::Crate &)` starts a whole-crate traversal.

The class exposes visitor overrides for `Trait`, `TraitItemType`, `Function`, `StructStruct`, `EnumItem`, `EnumItemTuple`, `EnumItemStruct`, and `EnumItemDiscriminant`. The private template `maybe_add_lang_item(const T &item)` encapsulates the per-node attribute check and insertion logic implemented in the `.cc` file.

## Control Flow
Control flow is visitor-driven. Callers hand the pass a crate through `go()`, which dispatches into `DefaultASTVisitor::visit(crate)`. Individual item overrides decide whether the current node can contribute a lang item, then continue walking child nodes through the default visitor.

Because the pass stores a reference to `Analysis::Mappings`, it mutates shared frontend state as it traverses.

## Dependencies
The header includes `rust-ast-visitor.h`, `rust-ast.h`, `rust-hir-map.h`, and `rust-item.h`. That reflects its role as a thin coordination layer between the AST traversal framework and the global mapping subsystem.

## Integration Points
Any pipeline stage that wants lang-item lookup data before HIR lowering must schedule this pass after parsing and attribute availability, but before semantic consumers need the mapping. The pass is structurally coupled to AST nodes exposing `get_outer_attrs()` and `get_node_id()`.

## Risks
The header hardcodes the set of node kinds treated as lang-item candidates. If the language surface or frontend support expands, the declaration list has to stay synchronized with the implementation and with semantic expectations.

Because the pass mutates shared mappings through a stored reference, misuse in repeated or partially invalid traversal contexts could introduce duplicate or stale entries unless the broader pipeline manages pass ordering carefully.

## Test/Build Signals
Build-time signals are straightforward: the pass must compile against `DefaultASTVisitor` and the referenced AST node classes. Runtime validation should confirm that traversing a parsed crate records expected lang items and that unsupported nodes are intentionally ignored rather than mishandled.

There are no local tests or assertions in the header. Verification primarily comes from integration tests in passes that consume lang-item mappings.
