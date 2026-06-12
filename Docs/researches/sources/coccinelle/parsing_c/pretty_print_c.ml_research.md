# Research: sources/coccinelle/parsing_c/pretty_print_c.ml

## Purpose
`pretty_print_c.ml` is the implementation of the C/C++ AST pretty printer for `Ast_c`. It reconstructs expressions, statements, declarations, types, initializers, attributes, top-level nodes, and selected control-flow nodes from AST/token metadata, and also exposes string helpers used by other subsystems.

## Important APIs/data structures
- `type 'a printer = 'a -> unit`: uniform printer function type.
- `type pretty_printers = { ... }`: bundle of printers for expressions, declarations, types, statements, fields, attributes, control-flow nodes, and names.
- `mk_pretty_printers ~pr_elem ~pr_space ~pr_nl ~pr_indent ~pr_outdent ~pr_unindent`: main factory that returns a self-recursive printer bundle parameterized by output primitives.
- `pp_*_simple` values: default printers backed by `Format` output.
- `pp_*_gen` values: lightweight adapters that construct printers when only element/space/newline callbacks are needed.
- `string_of_expression`, `string_of_ifdef_guard`, `string_of_flow`, `string_of_fullType`: convenience renderers for downstream diagnostics and serialization.
- `debug_info_of_node`: converts a control-flow graph node into a printable position-aware debug string.

## Control flow
- `mk_pretty_printers` defines a large mutually recursive printer family (`pp_expression`, `pp_statement`, `pp_decl`, `pp_type`, `pp_init`, etc.) around the supplied output callbacks.
- Each printer pattern-matches on `Ast_c` constructors and token lists (`ii`) and emits stored tokens via `pr_elem`, using `Impossible` exceptions when AST/token cardinality invariants are broken.
- Statement and declaration printers manage structural layout with `start_block`, `end_block`, `indent_if_needed`, comma/newline-aware list helpers, and specialized handling for compound statements, `if`/`ifdef` forms, loops, labels, macro declarations, and GCC/C++ extensions.
- Type printing routes through `pp_type_with_ident` and related helpers so it can print either full declarators or the “rest” of a multi-variable declaration.
- At the end of the module, default `Format`-based primitives are wired into `ppc`, which backs the exported `*_simple` and `string_of_*` helpers.

## Dependencies
- `Common`: utility combinators, formatting helpers, logging wrappers, `Impossible`.
- `Ast_c`: all AST node types, token info wrappers, fake info constructors, comment accessors.
- `Control_flow_c`: flow-node rendering and debug-node lookup.
- `Flag_parsing_c`: controls verbose unparsing and optional type/comment debug output.
- `Lib_parsing_c`: used by `debug_info_of_node` to extract source positions.

## Integration points
- Used by unparsing paths that need AST-driven reconstruction when token streams are unavailable or incomplete.
- Used by `pretty_print_engine.ml` through the exported `pp_*_simple` helpers.
- Used by test/debug code through `string_of_*` and `debug_info_of_node`.
- Reads annotation/comment/type metadata embedded in `Ast_c.info`, so it depends on earlier parse, comment-annotation, and type-annotation passes preserving token invariants.

## Risks
- The implementation is heavily coupled to exact token-count expectations in `Ast_c`; malformed or partially normalized AST nodes trigger `Impossible` exceptions.
- There is a large amount of hand-written pattern matching for GNU/C++/CPP-specific forms, so new AST constructors require synchronized updates here.
- Several control-flow node kinds only print debug labels via `pr2` rather than concrete syntax, so `flow` printing is diagnostic, not a full unparser.
- Optional debug modes (`pretty_print_type_info`, `pretty_print_comment_info`) change emitted output and can affect consumers if enabled unexpectedly.

## Test/build signals
- No tests are defined in this file.
- `test_parsing_c.ml` exercises pretty-print-adjacent flows via `--parse-unparse`, `--type-c`, and comment-annotation visualization, which are the clearest local signals for regressions.
- The file exports many signatures declared in `pretty_print_c.mli`; interface/implementation mismatch will fail at build time.
