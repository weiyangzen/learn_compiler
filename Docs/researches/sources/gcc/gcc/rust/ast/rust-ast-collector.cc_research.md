# Research: sources/gcc/gcc/rust/ast/rust-ast-collector.cc

## Purpose
`rust-ast-collector.cc` is the concrete implementation of `TokenCollector`, the Rust AST-to-token-stream serializer used for pretty-printing, debugging, and loss-limited source reconstruction. It walks nearly the entire Rust AST surface and emits a structured stream of tokens, indentation markers, newlines, comments, and node-description markers.

## Important APIs/data structures
The implementation is built around `TokenCollector`, `CollectItem`, and `TokenPtr`. Core helper routines include `collect_tokens`, `collect`, `trailing_comma`, `newline`, `indentation`, `increment_indentation`, `decrement_indentation`, `comment`, and `describe_node`. Structural helpers such as `visit_function_common`, `visit_closure_common`, and `visit_loop_common` reduce duplication for high-fanout syntax families. The file implements `visit(...)` overloads for crate/item roots plus path, expr, item, macro, pattern, stmt, type, and builtin-macro nodes including `InlineAsm`, `LlvmInlineAsm`, `FormatArgs`, and `OffsetOf`.

## Control flow
Traversal is recursive and mostly syntax-directed. Each overload emits delimiters and keywords in source order, then recurses into child nodes through `visit(...)`. Higher-level helpers in the header handle separator insertion, line emission, and block indentation, while this `.cc` file decides exact token sequences for each node kind. `describe_node` wraps each visit body with synthetic begin/end markers, which later allow `Dump` to inject optional AST comments without changing token logic. The collector maintains mutable state for `tokens`, `indent_level`, and the public `output_trailing_commas` flag.

## Dependencies
Direct dependencies are `rust-ast-collector.h`, `rust-ast.h`, `rust-builtin-ast-nodes.h`, `rust-diagnostics.h`, `rust-expr.h`, `rust-item.h`, `rust-keyword-values.h`, `rust-path.h`, `rust-system.h`, and `rust-token.h`. The implementation also relies heavily on token constructors like `Rust::Token::make(...)`, keyword/token enums such as `COMMA`, `LEFT_CURLY`, `SCOPE_RESOLUTION`, and the AST getters defined across the Rust frontend.

## Integration points
This file is the operational backend for `rust-ast-dump.{h,cc}`: `Dump::process` consumes the `CollectItem` stream produced here. It also integrates with every AST class through `accept_vis`, making it a cross-cutting consumer of node APIs and a pressure point for AST schema compatibility. The explicit handling of builtin macro nodes and inline assembly shows it is used beyond core parser output and must remain aligned with frontend extensions.

## Risks
The file is large and manually enumerates syntax rules, so coverage drift is the main maintenance risk: adding or changing any AST node usually requires a matching serializer update here. Many branches emit `UNDEF_LOCATION` tokens, which is acceptable for dumping but weak for precise source mapping. There is high duplication across similar visit methods, increasing the chance of punctuation or spacing inconsistencies. Because the collector is effectively a second encoding of Rust syntax, semantic changes in AST shape can silently degrade dumps until explicitly noticed.

## Test/build signals
There are strong local debug/build signals even without explicit tests: extensive `rust_assert`/`rust_unreachable` use, complete visitor surface coverage, and successful compilation against many AST headers all exercise interface consistency. The presence of specialized support for `FormatArgs`, `OffsetOf`, and assembly nodes suggests this file is expected to build in feature-rich configurations rather than only minimal AST subsets.
