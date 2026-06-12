# Research: sources/gcc/gcc/rust/parse/rust-parse-impl-path.hxx

## Purpose
`rust-parse-impl-path.hxx` implements parsing of Rust path syntaxes for simple paths, type paths, expression paths, and fully qualified paths in both type and expression contexts.

## Important APIs/Data Structures
- Core parser members are `parse_simple_path`, `parse_simple_path_segment`, `parse_path_ident_segment`, `parse_type_path`, `parse_type_path_segment`, `parse_type_path_function`, `parse_path_in_expression`, `parse_path_expr_segment`, `parse_qualified_path_in_expression`, `parse_qualified_path_type`, and `parse_qualified_path_in_type`.
- The file builds `AST::SimplePath`, `AST::SimplePathSegment`, `AST::PathIdentSegment`, `AST::TypePath`, `AST::TypePathSegment*`, `AST::TypePathFunction`, `AST::PathInExpression`, `AST::PathExprSegment`, `AST::QualifiedPathType`, `AST::QualifiedPathInExpression`, and `AST::QualifiedPathInType`.
- Error handling uses `Parse::Error::SimplePathSegment`, `Parse::Error::PathIdentSegment`, and `Parse::Error::Node`.
- It recognizes special identifiers and keywords including `super`, `self`, `Self`, `crate`, and `$crate`.

## Control Flow
- `parse_simple_path` optionally consumes a leading `::`, requires one segment, then loops over additional `::segment` pairs. It treats segment parse failure as either path end or hard child error depending on the error kind.
- `parse_simple_path_segment` and `parse_path_ident_segment` perform token-level dispatch over identifier-like keywords and `$crate`.
- `parse_type_path` parses an optional leading `::`, one required type-path segment, then additional `::segment` pairs.
- `parse_type_path_segment` parses an identifier segment first, then uses lookahead to decide among plain segments, generic-argument segments, or function-like segments.
- `parse_type_path_function` parses `(type, ... )` inputs and an optional return type.
- `parse_path_in_expression` is the expression-context analogue, collecting `AST::PathExprSegment` values and allowing turbofish-like generic arguments through `parse_path_expr_segment`.
- `parse_qualified_path_type` parses the `<Type as TypePath>` prefix shared by fully qualified paths, including a lexer split from `<<` into two `<` tokens when needed.
- `parse_qualified_path_in_expression` and `parse_qualified_path_in_type` then require `::` plus at least one appropriate segment and continue parsing further segments.

## Dependencies
- Includes `rust-parse.h`.
- Depends on parser helpers such as `parse_path_generic_args`, `parse_type`, `parse_function_return_type`, `expect_token`, and `lexer.split_current_token`.
- Uses token predicates and utilities from `Parse::Utils`, especially `is_simple_path_segment`.

## Integration Points
- Attribute parsing uses `parse_simple_path` for attribute names.
- Expression parsing uses `parse_path_in_expression` and both qualified-path routines as key null denotations.
- Macro parsing relies on `parse_simple_path` and also converts expression paths back into simple paths for macro invocations.
- Type parsing outside this file depends on `parse_type_path` and related helpers to represent named and fully qualified types.

## Risks
- The comment in `parse_qualified_path_in_expression` explicitly states that the grammar cannot always disambiguate expression-qualified vs type-qualified paths purely syntactically, so this file bakes in contextual assumptions.
- Several branches return error sentinel nodes with minimal recovery, which means a malformed segment can poison the entire surrounding parse.
- Handling of `LEFT_SHIFT` as split `< <` is a lexer/parser coordination hack; any tokenization change can break qualified-path parsing.

## Test/Build Signals
- No file-local tests are present.
- Build success depends on AST path node constructors, generic-argument parsing, and token utilities remaining stable.
- High-value regression coverage would include leading-`::` paths, `$crate`, turbofish segments, type-path functions, and fully qualified paths in both expression and type positions.
