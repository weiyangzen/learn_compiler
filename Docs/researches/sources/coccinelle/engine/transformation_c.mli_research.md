# Research: sources/coccinelle/engine/transformation_c.mli

## Purpose
This interface exposes the engine’s AST transformation entry point after matches have already been selected and numbered.

## Important APIs/Data Structures
- `transform : string -> string list -> Lib_engine.metavars_binding -> Lib_engine.numbered_transformation_info -> Control_flow_c.cflow -> Control_flow_c.cflow`
- The arguments encode rule name, disabled isomorphisms, inherited bindings, transformation witnesses, and the CFG to mutate.

## Control Flow
The comment states the transformation is performed by side effect on the AST even though a `cflow` is returned. Callers should therefore treat the function as both mutating and value-returning.

## Dependencies
The signature depends on `Lib_engine` and `Control_flow_c`, reflecting that it is downstream of matching and upstream of unparsing.

## Integration Points
This is the contract used by the main engine once witness trees have been normalized. It is the last major engine step before output generation.

## Risks
The interface does not make the side-effectful nature visible in its type beyond the comment. Callers may incorrectly assume the returned CFG is the only mutated artifact.

## Test/Build Signals
This interface is heavily validated by end-to-end `spatch` runs because incorrect transformations surface as wrong diffs or rewrite failures.
