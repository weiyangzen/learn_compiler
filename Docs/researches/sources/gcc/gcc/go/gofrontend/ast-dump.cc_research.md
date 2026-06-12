# Research: sources/gcc/gcc/go/gofrontend/ast-dump.cc

## Purpose
`ast-dump.cc` implements the Go frontend's AST/IR debug dump path behind the `-fgo-dump-ast` flag. It provides both file-based dumps for whole-program traversal and ad hoc debug helpers for statements, expressions, blocks, and types.

## Important APIs/data structures
- `Go_dump ast_dump_flag("ast")` registers the dump category that enables `Gogo::dump_ast`.
- `Ast_dump_traverse_blocks_and_functions` walks blocks, functions, and variables, emitting braces, function headers, and variable preinit blocks.
- `Ast_dump_traverse_statements` walks statements inside a block and delegates formatting to `Statement::dump_statement`.
- `Ast_dump_context` is the central formatter. In this file it supplies `dump`, `dump_block`, `dump_expression`, `dump_expression_list`, `dump_type`, `dump_operator`, indentation helpers, and `String_dump` writes.
- `Type_dumper` performs a deep type graph dump with stable per-run tags (`T0`, `T1`, ...), a worklist, and a visited map keyed by `Type*`.
- Debug entry points are `debug_go_expression`, `debug_go_statement`, `debug_go_statement_deep`, `debug_go_block`, `debug_go_block_deep`, and `debug_go_type`.

## Control flow
- `Gogo::dump_ast` checks `ast_dump_flag.is_enabled()` and, if set, constructs an `Ast_dump_context` and calls `dump`.
- `Ast_dump_context::dump` opens `<basename>.dump.ast`, stores `gogo_` and `ostream_`, then traverses the whole `Gogo` tree through `Ast_dump_traverse_blocks_and_functions`.
- Block traversal prints `{ ... }`, increases indentation, runs `Ast_dump_traverse_statements` over the block body, and skips normal subtree traversal because formatting is already explicit.
- Statement traversal calls `dump_statement`; if the statement is itself a block statement it recursively re-enters block/function traversal to emit nested structure.
- Function traversal prints the function name, parameter list, result variables, and full function type. Variable traversal looks only for preinit blocks and traverses those separately.
- The lower half of the file implements targeted debugging helpers and a separate deep type dumper. `Type_dumper::visit` repeatedly pops from a worklist, assigns/looks up tags, and dispatches on `Type::classification()` to print reachable type structure.

## Dependencies
- Depends directly on `gogo.h`, `expressions.h`, `statements.h`, and `types.h` for traversable IR nodes and type classification.
- Uses `ast-dump.h` for the `Ast_dump_context` interface and `go-dump.h` for dump-flag registration.
- Uses `go-c.h` and `go-diagnostics.h` for assertions, `go_unreachable`, and reporting file-open failures.
- Uses C++ iostream/file stream utilities for output plumbing.

## Integration points
- `Statement::dump_statement` and `Expression::dump_expression` are the formatting hooks; this file is only the traversal/orchestration layer.
- `Gogo::dump_ast` makes the dump available from the global frontend driver without changing normal compilation flow.
- Escape analysis uses `Ast_dump_context::dump_to_stream` indirectly for human-readable diagnostics via `Node::ast_format` in `escape.cc`.
- The deep type dumper is debugger-oriented, not export/import oriented; it introspects frontend `Type` graphs without involving `Backend`.

## Risks
- `op_string` hardcodes textual operator mappings and already carries a `FIXME` saying it may drift from parser/export/import symbol conventions.
- Temporary variable and unnamed label names are synthesized from raw addresses, so output is intentionally unstable across processes and unsuitable for golden diffing.
- `dump_expression_list(..., as_pairs=true)` manually increments the iterator inside the loop; malformed caller expectations would desynchronize pair formatting.
- The file writer silently disables AST dumping on open failure after emitting a diagnostic, so tooling depending on the dump file must handle absence.
- `Type_dumper` is robust for debugging, but unknown classifications only print a fallback marker; it does not fail hard, which can hide new type cases from dump consumers.

## Test/build signals
- Build-time signal is strong because this file must compile against the full frontend IR surface: traversals, dump hooks, type classifications, and diagnostics.
- Runtime signal is mostly manual/debug-driven: `-fgo-dump-ast` should emit `<basename>.dump.ast`, while the `debug_go_*` helpers are intended for debugger sessions.
- Assertions such as `go_assert(no->is_function())` and `go_unreachable()` act as invariants during debug builds and expose tree-shape regressions quickly.
