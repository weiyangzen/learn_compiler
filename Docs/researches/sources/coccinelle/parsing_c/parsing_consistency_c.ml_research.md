# Research: sources/coccinelle/parsing_c/parsing_consistency_c.ml

## Purpose
This module performs a post-parse consistency pass that looks for identifiers used both as ordinary identifiers and typedef names. When it detects a likely mismatch, it rewrites selected AST sites to use `NamedType` or `SizeOfType` instead of identifier expressions.

## Important APIs/Data Structures
- `class_ident = CIdent | CTypedef`: local classification used for conflict detection.
- `ident_to_typename`: helper constructing `Ast_c.NamedType`.
- `consistency_checking2`: main analysis and rewrite function.
- `consistency_checking`: profiled wrapper exposed publicly.

## Control Flow
- First pass: visit expressions and types, counting identifier occurrences by class in a nested hash table.
- Second pass: analyze per-name counts; if both classes appear, rank them and decide whether some identifiers should be promoted to typedefs.
- Third pass: if promotions are needed, rebuild the AST with a visitor that rewrites `DefineExpr` and `sizeof(<ident>)` patterns into type forms.

## Dependencies
- Uses `Common`, `Visitor_c`, `Ast_c`, and `Flag_parsing_c` logging wrappers.
- Relies on `Ast_c` expression/type representation details, especially `SizeOfExpr`, `ParenExpr`, and `NamedType`.

## Integration Points
- `parse_c.ml` runs this pass after assembling the parsed `program2`.
- Later semantic/matching phases benefit from cleaner typedef-vs-identifier classification.

## Risks
- The conflict heuristic is global and count-based; it does not model lexical scope, so rare local shadowing cases can still be misclassified.
- The rewrite phase only handles a limited set of expression forms.
- Logging mentions unresolved TODO paths, indicating intentionally incomplete conflict handling.

## Test/Build Signals
- The pass is wrapped in `Common.profile_code "C consistencycheck"`, showing it is part of the standard parse pipeline.
- There are no dedicated tests in the file; correctness is inferred from improved downstream AST interpretation.
