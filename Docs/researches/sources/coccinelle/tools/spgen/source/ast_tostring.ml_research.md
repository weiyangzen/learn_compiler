# Research: sources/coccinelle/tools/spgen/source/ast_tostring.ml

## Purpose
Converts selected `Ast_cocci` base values into printable strings for generated SmPL output.

## Important APIs/Data Structures
- `between_tostring` joins lists with a formatter.
- Exported formatters cover meta names, constants, storage/sign qualifiers, include paths, unary/fix/logical/arithmetic operators, and `when` modifiers.

## Control Flow
The module is a pure formatter library: each function pattern-matches a small AST enum and returns the concrete SmPL/C textual form.

## Dependencies
Depends on `Ast_cocci` stringification helpers such as `string_of_structUnion`, `string_of_arithOp`, and related enum printers.

## Integration Points
Consumed by `rule_body.ml` and `meta_variable.ml` to unparse AST fragments and construct readable generated rules.

## Risks
Coverage is intentionally partial: only the base types needed by `spgen` are implemented. New AST constructors require manual updates here.

## Test/Build Signals
No standalone tests. Correctness is indirectly exercised through generated script output and regression comparisons.
