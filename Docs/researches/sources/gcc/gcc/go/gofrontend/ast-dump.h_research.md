# Research: sources/gcc/gcc/go/gofrontend/ast-dump.h

## Purpose
`ast-dump.h` declares the frontend AST dump context used for debug rendering of Go IR nodes. It is the public formatting surface consumed by statements, expressions, and debugging utilities.

## Important APIs/data structures
- `class Ast_dump_context : public String_dump` is the only major type in the header.
- Constructor `Ast_dump_context(std::ostream* out = NULL, bool dump_subblocks = true)` controls output target and whether nested blocks should be expanded.
- Core entry point `dump(Gogo*, const char* basename)` emits a whole-program dump to a file.
- Node-formatting methods are `dump_block`, `dump_type`, `dump_expression`, `dump_expression_list`, `dump_typed_identifier`, `dump_typed_identifier_list`, `dump_temp_variable_name`, `dump_label_name`, and `dump_operator`.
- `print_indent`, `indent`, and `unindent` manage textual nesting.
- `write_c_string` and `write_string` fulfill the `String_dump` interface expected by `Statement::dump_statement` and `Expression::dump_expression`.
- Static helpers `dump_to_stream(const Statement*, std::ostream*)` and `dump_to_stream(const Expression*, std::ostream*)` expose shallow formatting without requiring a full dump file.
- Stored state is small and formatting-specific: `indent_`, `offset_`, `dump_subblocks_`, `ostream_`, and `gogo_`.

## Control flow
- Typical whole-program use is `Gogo::dump_ast` constructing an `Ast_dump_context`, then calling `dump`.
- Typical single-node use is any consumer constructing the context with an existing stream and invoking `dump_statement` or `dump_expression` indirectly through the node.
- Since the class implements `String_dump`, formatting control in practice flows from IR node methods back into the context's write helpers.
- The `dump_subblocks_` flag exists to switch between deep and shallow printing; debugger helpers in `ast-dump.cc` rely on that distinction.

## Dependencies
- Inherits from `String_dump` declared in `string-dump.h`.
- Forward-declares `Expression`, `Expression_list`, `Named_object`, `Statement`, and `Gogo` to keep compile-time coupling low.
- Uses frontend types such as `Type`, `Typed_identifier`, `Typed_identifier_list`, `Unnamed_label`, `Operator`, and `Block` via declarations pulled in transitively where implemented.

## Integration points
- Statement and expression classes format themselves against this interface rather than writing directly to streams.
- Escape analysis and debugger helpers use the static `dump_to_stream` helpers to attach readable AST fragments to diagnostics.
- The class is deliberately frontend-facing; it does not depend on `Backend`, export data, or code generation structures.

## Risks
- The interface exposes raw pointers almost everywhere, so callers must pass well-formed IR nodes and a valid stream when not using file-based `dump`.
- `gogo_` is stored internally and only initialized by `dump`; any future method that assumes it outside that path would be fragile.
- The API surface is broad enough that changes to node classes often require synchronized updates in the implementation to avoid partial or stale dumps.

## Test/build signals
- Header health is mostly compile-time: any mismatch between declarations here and implementations or IR dump-call sites will fail quickly.
- The existence of static stream helpers indicates expected use in diagnostics and debugger workflows rather than standalone unit tests.
- Because the class subclasses `String_dump`, successful builds also confirm compatibility with the frontend's generic string-dump contract.
