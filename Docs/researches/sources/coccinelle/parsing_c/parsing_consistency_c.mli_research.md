# Research: sources/coccinelle/parsing_c/parsing_consistency_c.mli

## Purpose
This interface exposes a single AST post-processing pass that repairs typedef consistency issues after parsing.

## Important APIs/Data Structures
- `consistency_checking : Ast_c.program -> Ast_c.program`
- The interface comment clarifies the intended behavior: change some `Ident` expressions into `NamedType`, especially in function arguments.

## Control Flow
- The API is pure at the type level: take a program, return a program.
- Internally it is expected to analyze and rewrite, but the interface keeps the contract intentionally simple.

## Dependencies
- Depends only on `Ast_c.program` in the public signature.

## Integration Points
- `parse_c.ml` applies this pass directly before additional AST decoration.
- Other callers could reuse it on parser outputs built through alternate entry points.

## Risks
- The narrow signature hides heuristic behavior, so callers may assume a stronger semantic guarantee than the implementation provides.

## Test/Build Signals
- Strong type signature and inline behavioral comment are the only build-time signals here.
- No direct testing surface is exposed.
