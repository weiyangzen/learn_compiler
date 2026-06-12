# Research: sources/gcc/gcc/rust/ast/rust-ast-collector.h

## Purpose
`rust-ast-collector.h` declares the token-collection layer used to turn Rust AST nodes into a structured printable stream. It provides both the `CollectItem` carrier type and the `TokenCollector` visitor that accumulates tokens plus layout/debug metadata.

## Important APIs/data structures
`CollectItem` is the central tagged record. Its `Kind` enum distinguishes `Comment`, `InternalComment`, `BeginNodeDescription`, `EndNodeDescription`, `Newline`, `Indentation`, and `Token`. It offers factories like `make_comment`, `make_internal_comment`, `make_begin_node_description`, and `make_end_node_description`, plus typed accessors guarded by `rust_assert`. `TokenCollector` derives from `ASTVisitor`, owns `std::vector<CollectItem> tokens` and `size_t indent_level`, and exposes `collect_tokens()` and `collect()` for consumers. Public state `output_trailing_commas` toggles whether helper emission adds commas after elements.

## Control flow
The header defines the collector’s reusable traversal skeleton. Generic helpers `visit_items_joined_by_separator`, `visit_as_line`, `visit_items_as_lines`, and `visit_items_as_block` encode line-oriented emission patterns, while small private state mutators handle indentation and comments. The numerous `visit(...)` declarations show that the collector is a full traversal backend, but actual node-specific token emission is deferred to the `.cc` implementation.

## Dependencies
Direct includes are `rust-token.h`, `rust-ast-visitor.h`, `rust-ast.h`, `rust-ast-full.h`, and `rust-system.h`. Through those headers the file depends on the full Rust AST class graph, `TokenPtr`, `TokenId`, `Visitable`, and GCC-style diagnostic/assert helpers.

## Integration points
`TokenCollector` is designed to sit between raw AST objects and text-oriented tooling. `Dump` consumes `CollectItem` streams directly, while any caller that only needs lexical tokens can use `collect_tokens()`. Because the class inherits `ASTVisitor` and offers templated `visit(T&)` / `visit(std::unique_ptr<T>&)` adapters, it integrates cleanly with `accept_vis` on AST nodes and with generic code that only knows the root node type.

## Risks
The collector API mixes semantic tokens and presentation markers in one stream, which is convenient for dumping but makes consumers sensitive to `CollectItem::Kind` semantics. `CollectItem` stores variant payloads in overlapping fields without a discriminated union, so correctness depends on callers respecting `kind` and the accessor asserts. The exposed mutable flag `output_trailing_commas` also means formatting behavior can vary across callers without any stronger configuration boundary.

## Test/build signals
The file has a clear include guard `RUST_AST_COLLECTOR_H`, typed accessors with assertions, and helper templates that encode common formatting behavior centrally. There are no local tests, so build confidence comes from the collector implementation compiling against the full AST and from downstream dump/debug tooling exercising the emitted stream structure.
