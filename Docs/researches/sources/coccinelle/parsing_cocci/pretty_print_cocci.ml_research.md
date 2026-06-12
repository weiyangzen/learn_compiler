# Research: sources/coccinelle/parsing_cocci/pretty_print_cocci.ml

## Purpose
`pretty_print_cocci.ml` renders semantic Coccinelle ASTs back into textual `.cocci` syntax. It is both a debugging/inspection printer and a source regeneration utility for rules, rule elements, expressions, statements, dependencies, and script headers.

## Important APIs/data structures
- Global formatting flags:
  `print_plus_flag`, `print_minus_flag`, `print_newlines_disj`.
- Core public printers:
  `unparse`, `unparse_to_string`, `expression`, `expression_to_string`, `ident`, `declaration`, `statement`, `statement_dots`, `rule_elem`, `rule_elem_to_string`, `dependency`.
- Low-level rendering helpers:
  `mcode`, `print_mcodekind`, `print_around`, `print_string_befaft`, `dots`, `nest_dots`, `print_disj_list`.
- Recursive printers cover most AST categories:
  identifiers, expressions, operators, types, declarations, attributes, fields, initializers, parameters, rule elements, statements, directives, include paths, and top-level rules.
- `anything : (Ast.anything -> unit) ref` plus `pp_print_anything` provide a dynamic printer dispatch for tagged AST fragments.

## Control flow
- Rendering starts from fine-grained token printers (`mcode`, `print_mcodekind`) that honor before/after text and patch markers.
- Recursive mutually recursive functions walk the `Ast_cocci` structure category by category and emit syntax using `Format` boxes and helper combinators.
- `unparse_cocci_mv` prints metavariable declarations for a rule header, while `top_level` and `rule` print code bodies.
- `unparse` branches by rule kind:
  script rules produce `@script`/`@initialize`/`@finalize` headers,
  cocci rules print the `@rule@` header, metavariable declarations, `@@`, and the formatted body.
- `*_to_string` helpers wrap printers with `Common.format_to_string` for diagnostics and error messages.

## Dependencies
- Heavy dependency on `Ast_cocci` constructors and helper functions like `string_of_*`, `unwrap`, `unwrap_mcode`, and `fullType_iter`.
- Uses formatting/utilities from `Common`, `Format`, `Printf`, and `Str`.

## Integration points
- `parse_cocci.ml` uses `Pretty_print_cocci.rule_elem_to_string` and `dependency` in diagnostics and debug output.
- Other analysis passes can convert AST fragments back to human-readable text through `*_to_string` functions.
- The printer understands patch markers and dependency syntax, so it is a natural inspection tool for transformed rules.

## Risks
- The printer is large and manually structured; adding new AST constructors requires touching many mutually recursive cases.
- Several cases explicitly omit or simplify some metadata, for example comments about missing constraints on some metavariable declarations.
- Global mutable flags control output shape, so nested or concurrent printing could interfere if not carefully scoped.
- Pretty-print stability matters for diagnostics and round-tripping; small formatting changes can affect tests or downstream text consumers.

## Test/build signals
- The wide public printer surface and mutual recursion make compile-time exhaustiveness and integration tests important.
- `*_to_string` helpers are likely used in error reporting, so regression tests should cover representative rule elements, dependencies, and script headers.
- Round-trip or golden-file tests would be strong signals because the module’s value is mostly textual fidelity.
