# Research: sources/coccinelle/tools/spgen/source/disj_generator.ml

## Purpose
Handles disjunction-specific context-rule generation, including the split between the main context rule and an auxiliary disjunction rule when mixed match/patch cases would otherwise create false positives.

## Important APIs/Data Structures
- Function-type aliases for statement/string/expression/identifier/declaration/field handlers
- `handle_disj`
- Generators `generate_statement`, `generate_expression`, `generate_ident`, `generate_declaration`, `generate_field`

## Control Flow
`handle_disj` reads per-case patch booleans from `Snapshot`, decides whether all cases are equivalent or require split generation, optionally freezes position counters across cases, and routes output into the main result and optional disjunction result. Specialized `generate_*` helpers inject a single shared position into each supported disjunction kind.

## Dependencies
Uses `Ast0_cocci`, `Snapshot`, and `Position_generator`.

## Integration Points
Called from `rule_body.ml` whenever visitor traversal encounters disjunction nodes that need custom generation rather than default unparsing.

## Risks
The logic is sensitive to `at_top`, position freezing, and `Snapshot.no_gen` state. Unsupported AST forms or wrong disjunction metadata can produce false positives or hard failures.

## Test/Build Signals
Its behavior is indirectly validated by disjunction examples and regression tests that compare expected generated scripts.
