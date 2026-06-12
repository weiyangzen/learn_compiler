# Research: sources/gcc/gcc/rust/ast/rust-collect-lang-items.cc

## Purpose
`rust-collect-lang-items.cc` implements a pre-lowering AST visitor that discovers Rust lang items from outer attributes and records them in the frontend’s global mappings. The pass exists because later resolution stages need lang-item lookups before HIR lowering is complete.

## Important APIs/Data Structures
The local template `get_lang_item_attr()` scans `get_outer_attrs()` on AST nodes, checks attribute names through `Analysis::Attributes::is_known()`, extracts the string payload of `#[lang = \"...\"]`, and converts it with `LangItem::Parse()`.

`CollectLangItems::maybe_add_lang_item()` is the central helper. When a supported node has a lang-item attribute, it calls `mappings.insert_lang_item_node(kind, item.get_node_id())`. The file provides visitor overrides for `Trait`, `TraitItemType`, `Function`, `StructStruct`, and the enum-variant node families.

## Control Flow
The pass is a normal `DefaultASTVisitor` traversal. Each override first calls `maybe_add_lang_item(item)` for the current node and then delegates back to `DefaultASTVisitor::visit(item)` so child nodes are still traversed.

Attribute scanning is linear over each node’s outer attributes. Unknown attributes are reported with `rust_error_at`, but traversal continues. Once a `lang` attribute is found and parsed, the helper returns early with the parsed `LangItem::Kind`.

## Dependencies
The file depends on `rust-collect-lang-items.h`, `rust-attribute-values.h`, `rust-attributes.h`, `rust-hir-map.h`, `rust-item.h`, and AST visitor/collector headers. The significant external dependency is `Analysis::Mappings`, which is the storage location for the discovered lang-item-to-node mapping.

## Integration Points
This pass bridges syntax-level attributes to semantic frontend infrastructure. Any later code that resolves lang items such as `Option::Some`, `Result::Ok`, iterator traits, or `Try` support depends on the mapping populated here. The desugaring passes in this subset indirectly rely on this machinery because they build paths from `LangItem::Kind` values.

## Risks
Coverage is deliberately selective: only node kinds explicitly visited can become lang items through this pass. If the frontend later supports lang items on additional constructs but this visitor is not updated, resolution will silently miss them.

The pass also trusts `extract_string_literal(attr)` after confirming the path is `lang`, using `rust_assert` to require a value. Malformed but parser-accepted attributes could therefore turn into hard assertions rather than graceful diagnostics.

## Test/Build Signals
Useful signals are frontend tests that attach `#[lang = \"...\"]` to traits, associated types, functions, structs, and enum variants, then verify semantic consumers can resolve those items. Unknown attribute diagnostics and duplicate or malformed lang items are also relevant behavior to exercise.

The file itself has no direct tests. Compile-time success mainly checks template instantiation and visitor override correctness; runtime correctness depends on the global mappings populated during AST traversal.
