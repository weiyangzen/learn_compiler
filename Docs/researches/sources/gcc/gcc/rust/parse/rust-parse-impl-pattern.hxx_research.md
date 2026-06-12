# Research: sources/gcc/gcc/rust/parse/rust-parse-impl-pattern.hxx

## Purpose
`rust-parse-impl-pattern.hxx` implements Rust pattern parsing, including alternation patterns, literals, ranges, identifier/binding patterns, reference patterns, tuple/grouped patterns, slice patterns, struct and tuple-struct patterns, macro invocations in pattern position, and qualified/path-based patterns.

## Important APIs/Data Structures
- Main parser members are `parse_pattern`, `parse_pattern_no_alt`, `parse_reference_pattern`, `parse_grouped_or_tuple_pattern`, `parse_slice_pattern`, `parse_identifier_pattern`, `parse_ident_leading_pattern`, `parse_struct_pattern_elems`, `parse_struct_pattern_field`, `parse_struct_pattern_field_partial`, `parse_literal_or_range_pattern`, and `parse_range_pattern_bound`.
- The file constructs many AST pattern nodes, including `AltPattern`, `LiteralPattern`, `WildcardPattern`, `RestPattern`, `ReferencePattern`, `GroupedPattern`, `TuplePattern`, `SlicePattern`, `PathInExpression`, `QualifiedPathInExpression`, `RangePattern`, `TupleStructPattern`, and `StructPattern`.
- It also interacts with helper AST structures like `TuplePatternItemsNoRest`, `TuplePatternItemsHasRest`, `StructPatternElements`, and range-bound wrapper nodes.

## Control Flow
- `parse_pattern` handles optional leading `|`, parses one no-alt pattern, then folds any following `|`-separated alternates into an `AltPattern`.
- `parse_pattern_no_alt` is the central dispatcher. It switches on the current token to choose among literal forms, `_`, `..`, reference/binding starters, grouped/tuple/slice patterns, qualified paths, plain paths, tuple-struct patterns, struct patterns, macro invocations, or range-pattern continuations.
- For path-leading inputs, it first parses a path or qualified path, then inspects the next token to decide whether the result is a path pattern, range lower bound, macro invocation, tuple-struct pattern, or struct pattern.
- `parse_reference_pattern` distinguishes `&` from `&&`, consumes optional `mut`, and then requires an inner pattern.
- `parse_grouped_or_tuple_pattern` uses lookahead and commas to distinguish grouped patterns from tuple patterns, including rest-pattern handling such as leading `(.., ...)` forms.
- Later helpers in the file expand this into slice-pattern, identifier-binding, and struct-field parsing, based on the function inventory and the already visible tuple/reference logic.

## Dependencies
- Includes `rust-parse.h`.
- Depends on path parsing, macro parsing, tuple-struct item parsing, and various AST pattern/container classes.
- Uses diagnostics via `add_error`, token skipping/lookahead, and token-to-range-kind conversion through `AST::tokenid_to_rangekind`.

## Integration Points
- Match-arm parsing and any syntax that expects patterns depend on this file for the AST shape of scrutinee patterns.
- It calls into path parsing for both simple and qualified path forms and into macro parsing for `path!` patterns.
- Expression parsing indirectly depends on consistent path and qualified-path handling here because several constructs are syntactically adjacent.

## Risks
- Pattern parsing performs extensive syntactic disambiguation against paths, ranges, tuple structs, structs, and macro invocations; small lookahead changes can alter which AST family gets produced.
- Recovery is mostly immediate failure plus diagnostics, so malformed nested patterns can abort larger pattern constructs quickly.
- Tuple/grouped and ranged tuple pattern handling is intricate and likely sensitive to trailing-comma/rest-edge cases.

## Test/Build Signals
- No embedded selftests appear in this file.
- Build success depends on compatibility with AST pattern classes and parser helpers from the surrounding implementation bundle.
- Valuable regression signals would cover alternation precedence, negative literal/range patterns, `&` vs `&&`, tuple/grouped disambiguation, rest patterns, struct/tuple-struct patterns, and macro invocations in pattern position.
