# Research: sources/gcc/gcc/rust/ast/rust-ast-dump.h

## Purpose
`rust-ast-dump.h` declares the high-level AST dumping interface used to print Rust AST nodes as formatted text. It wraps token collection and rendering policy behind one small `Dump` class.

## Important APIs/data structures
The main type is `class Dump`. Its nested `Configuration` struct controls three independently toggled output classes: `InternalComment`, `NodeDescription`, and `Comment`. The class exposes constructors with optional configuration and excluded-node filtering, root methods `go(AST::Crate&)` and `go(AST::Item&)`, a templated `process(T&)` routine, and a static `debug(Visitable&)` helper. Private state includes the target `std::ostream &stream`, an `Indent` object, configuration flags, and `std::set<std::string> excluded_node`.

## Control flow
`process(T&)` is the core workflow declared in the header. It creates a `TokenCollector`, visits the target node, then iterates the returned `CollectItem` stream and emits text according to item kind. Tokens are spaced using `require_spacing(previous, current)`, indentation items emit four-space multiples, newline items reset the previous token, and comment/debug items are conditionally rendered from configuration. The excluded-node set filters begin/end node description comments by name.

## Dependencies
Direct includes are `rust-ast-visitor.h`, `rust-ast.h`, `rust-ast-full.h`, `rust-dump.h`, `rust-system.h`, and `rust-ast-collector.h`. The file therefore depends on the full AST, token collection machinery, `TokenPtr`, and the `Indent` helper type from `rust-dump.h`.

## Integration points
`Dump` is the text-facing consumer of `TokenCollector`. Any subsystem with an AST root can call `go` or `process`, while debugger sessions can use the global `debug(...)` declarations at the bottom of the header without qualifying the namespace. The configuration knobs also make this file the place where structural AST commentary is optionally surfaced to developers.

## Risks
The `process` template hardcodes rendering rules inline in the header, so any logic change forces recompilation of all translation units including it. The excluded-node filter is string-based rather than enum-based, which is flexible but brittle if node-description labels change. Because the class mixes token rendering and debug annotation decisions, formatting and introspection concerns are coupled.

## Test/build signals
This header is guarded by `RUST_AST_DUMP_H` and provides a self-contained dumping workflow that should compile anywhere the full AST and collector are available. The inline `process` method is a strong compile-time integration test of `CollectItem` accessors and token APIs, but there are no explicit unit tests in the file.
