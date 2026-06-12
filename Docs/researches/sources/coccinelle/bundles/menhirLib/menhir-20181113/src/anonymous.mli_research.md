# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/anonymous.mli

## Purpose
This interface exposes the pass that removes anonymous grammar rules from a partial grammar.

## Important APIs/Data Structures
- `transform_partial_grammar : partial_grammar -> partial_grammar` is the sole public function.

## Control Flow
The interface suggests a pure source-to-source transformation stage in the front-end pipeline before later analyses that expect explicit named rules.

## Dependencies
It opens `Syntax` and works on `partial_grammar`.

## Integration Points
This pass should run before sort inference and selective expansion, both of which assume anonymous parameters no longer exist.

## Risks
The signature cannot express the stronger postcondition that anonymous rules are fully eliminated, so downstream code relies on convention and phase ordering.

## Test/Build Signals
Pipeline tests should confirm that invoking this pass is sufficient to remove all anonymous-rule constructors from the grammar AST.
