# Research: sources/gcc/gcc/rust/parse/rust-parse-impl-expr.hxx

## Purpose
`rust-parse-impl-expr.hxx` is the main expression parser implementation for the GCC Rust frontend. It covers block-like expressions, literals, closures, control-flow expressions, loops, arrays, grouped/tuple expressions, struct expressions, and the Pratt parser machinery for prefix/infix/postfix expression parsing.

## Important APIs/Data Structures
- High-level entry points include `parse_expr(...)`, `parse_block_expr`, `parse_grouped_expr`, `parse_closure_expr`, `parse_if_expr`, `parse_if_let_expr`, `parse_loop_expr`, `parse_while_loop_expr`, `parse_for_loop_expr`, `parse_match_expr`, `parse_array_expr`, and `parse_const_block_expr`.
- Pratt-parser internals are `left_denotations`, `null_denotation`, `null_denotation_path`, `null_denotation_not_path`, and `left_denotation`.
- The file constructs a wide range of AST nodes: `BlockExpr`, `ConstBlock`, `GroupedExpr`, `ClosureExpr`, `LiteralExpr`, `ReturnExpr`, `TryExpr`, `BreakExpr`, `ContinueExpr`, `IfExpr*`, `LoopExpr*`, `PathInExpression`, `QualifiedPathInExpression`, `IdentifierExpr`, `MacroInvocation`, `StructExpr*`, `ArithmeticOrLogicalExpr`, comparison nodes, assignment nodes, call nodes, field/index/tuple-index access nodes, and range/await/error-propagation expressions.
- Error channels use `tl::expected<..., Parse::Error::Node>` for many structured parsers and `tl::expected<..., Parse::Error::Expr>` for Pratt parsing.
- `ParseRestrictions` materially affects behavior, especially `expr_can_be_null`, `expr_can_be_stmt`, and `can_be_struct_expr`.

## Control Flow
- `parse_block_expr` parses `{ ... }` blocks by consuming optional inner attributes, then repeatedly calling `parse_stmt_or_expr()` until `}`. It differentiates accumulated statements from a final tail expression.
- Specialized parsers such as `parse_literal_expr`, `parse_return_expr`, `parse_try_expr`, `parse_if_expr`, and `parse_if_let_expr` branch directly on tokens and recursively invoke expression or block parsing for child constructs.
- The Pratt pipeline begins in `parse_expr`. It first handles null-expression stop tokens when permitted, then obtains a prefix/null denotation, and finally repeatedly folds in higher-binding-power infix/postfix operators through `left_denotations`.
- `null_denotation` splits path-leading tokens from everything else. Path-leading forms route through `parse_path_in_expression` and then `null_denotation_path`, which further disambiguates among paths, macro invocations, tuple/struct expressions, and identifier expressions.
- `null_denotation_not_path` handles literals, qualified paths, grouped/tuple expressions, and other non-path starters after the current token is already consumed.
- `left_denotation` dispatches on infix/postfix tokens including arithmetic, comparison, lazy boolean operators, casts, assignments, ranges, `?`, `.`, calls, and indexing. For `.` it performs additional lookahead to distinguish `.await`, tuple indexing, field access, and method calls, including token splitting for mis-lexed tuple-index chains like `1.0`.
- Control-flow parsers such as `parse_if_expr` and `parse_if_let_expr` explicitly recurse into `else if` and `else if let` forms by calling themselves or each other.

## Dependencies
- Includes only `rust-parse.h` directly, but depends on a large parser/AST surface supplied by that umbrella include.
- Relies on parser helpers such as `parse_stmt_or_expr`, `parse_inner_attributes`, `parse_type_no_bounds`, `parse_closure_param`, `parse_match_arm_pattern`, `parse_lifetime`, `parse_tuple_struct_items`, `parse_outer_attributes`, `parse_macro_invocation_partial`, and many expression-specific subparsers in the same file.
- Uses token utilities like `left_binding_power`, `lexer.split_current_token`, `skip_after_end_block`, and token IDs from the Rust lexer.

## Integration Points
- This file is the central expression frontend and depends directly on path parsing, pattern parsing, macro parsing, and attribute parsing from the other parser implementation headers in this work item.
- It is also where the parser translates lexer quirks into AST structure, such as converting split shift tokens into qualified paths or breaking float-looking tuple indexes into integer-dot-integer token sequences.
- Statement parsing and downstream semantic analysis both depend on the AST shape and recovery choices produced here.

## Risks
- The file contains many explicit TODO/HACK comments, especially around recovery, struct-expression disambiguation, and identifier-vs-path handling. Those are active maintainability risks rather than cosmetic notes.
- Pratt parsing behavior depends on binding-power tables and subtle `ParseRestrictions`; small changes can shift precedence or accidentally allow/disallow struct expressions in control-flow conditions.
- `null_denotation_path` currently returns a single-segment path as `IdentifierExpr` rather than a path node, which is called out in a FIXME and may have downstream semantic implications.
- Recovery is uneven: some branches call `skip_after_end_block`, many only emit an error and return failure, and others intentionally accept null expressions.

## Test/Build Signals
- No local selftests are embedded in this file.
- Build success depends on broad compatibility with parser declarations and the AST class hierarchy because this file instantiates a large portion of the parser template surface.
- High-value regression signals would cover Pratt precedence/associativity, attribute-prefixed expressions, struct-vs-block ambiguity, `if let` recursion, macro invocations in expression position, tuple-index token splitting, and null-expression handling after `return`/`break`.
