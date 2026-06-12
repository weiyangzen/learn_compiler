# Research: sources/coccinelle/parsing_c/type_annoter_c.mli

## Purpose
`type_annoter_c.mli` exposes the public entry point for the side-effecting AST type-annotation pass and the abstract environment it operates on.

## Important APIs/data structures
- `type environment`: abstract nested-scope environment type.
- `initial_env : environment ref`: mutable initial environment seed, intended to be customizable.
- `annotate_program : environment -> Ast_c.toplevel list -> (Ast_c.toplevel * environment Common.pair) list`: annotate a program and return each toplevel with its before/after environment pair.

## Control flow
- The interface itself is declarative only.
- The return type reveals an important contract: the annotater is not just mutating AST nodes, it also tracks environment transitions around each top-level element.

## Dependencies
- `Ast_c.toplevel`
- `Common.pair`

## Integration points
- Used by parser test/debug flows and any semantic consumer that wants enriched AST types.
- The abstract `environment` type hides the scope-stack implementation while allowing callers to preserve and thread environments across files.

## Risks
- The signature advertises side effects in comments but cannot enforce them; callers must understand that AST nodes are mutated.
- `initial_env` being a `ref` means process-wide initialization is mutable.

## Test/build signals
- Build-time interface checking is the direct signal.
- Runtime validation mainly comes through callers such as `test_parsing_c.ml`.
