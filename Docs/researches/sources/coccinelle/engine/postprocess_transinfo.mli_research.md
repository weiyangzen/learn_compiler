# Research: sources/coccinelle/engine/postprocess_transinfo.mli

## Purpose
This interface exposes postprocessing of raw transformation witnesses into numbered transformation information plus environments to inherit after a rule completes.

## Important APIs/Data Structures
- `reset_fresh_counter : unit -> unit`
- `process : Ast_cocci.meta_name list -> inherited_env -> same_env_fn -> witness_trees -> numbered_transformation_info * inherited_envs`
- The signature makes the output shape explicit: indexed transformation triples plus a list of reduced environments.

## Control Flow
The interface shows that callers must provide both a list of metavariables that are used later and an environment-equivalence predicate. That design pushes policy about environment equality to the caller while keeping fresh-variable handling internal.

## Dependencies
It depends on `Ast_cocci`, `Lib_engine`, and `Control_flow_c` types. The exposed types align exactly with the transformer’s expected input.

## Integration Points
This is the contract between match accumulation and AST rewriting. Any caller orchestrating multi-rule application can use it to normalize witness data before transformation.

## Risks
The long signature encodes several invariants informally, especially the meaning of the `same_env` callback and the nested witness-tree list shape. Misuse is easy if a caller does not already understand the engine’s witness model.

## Test/Build Signals
Build-time checking is useful here because the output feeds directly into transformation. Runtime validation should focus on fresh-variable handling and repeated-witness grouping.
