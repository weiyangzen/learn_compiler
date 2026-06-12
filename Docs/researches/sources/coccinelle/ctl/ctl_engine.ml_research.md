# Research: sources/coccinelle/ctl/ctl_engine.ml

## Purpose
Implements the generic witness-producing CTL model-checking engine that evaluates formulas over control-flow graphs while carrying metavariable substitutions.

## Important APIs/Data Structures
Defines functor inputs `SUBST`, `GRAPH`, and `PREDICATE`, exposes `OGRAPHEXT_GRAPH`, and implements `CTL_ENGINE` with `sat`, benchmark counters, trace bookkeeping, set/fixpoint helpers, substitutions, and witness structures.

## Control Flow
Evaluation starts from `sat`, which recursively interprets CTL constructors, computes fixpoints for temporal operators, navigates predecessor/successor relations, merges environments, and accumulates witness trees. Optional step limits and tracing flags wrap that core traversal.

## Dependencies
Depends on `Ast_ctl`, `Common`, `Format`, `Ograph_extended`, OCaml sets/maps, and mutable tuning flags from neighboring modules.

## Integration Points
This is the semantic core behind CTL reasoning in Coccinelle. `wrapper_ctl` instantiates it for wrapped predicates and `test_ctl.ml` exercises it with example graphs.

## Risks
The combination of recursion, fixpoint iteration, substitution algebra, and many optimization toggles makes regressions likely to appear as wrong matches, performance explosions, or broken witness trees.

## Test/Build Signals
Strong signals include successful functor instantiation, passing CTL examples, and stable benchmark/trace behavior when debugging complex formulas.
