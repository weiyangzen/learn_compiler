# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/SelectiveExpansion.mli

## Purpose
This interface exposes the selective-expansion pass that rewrites parameterized grammars after sort inference.

## Important APIs/Data Structures
- `type mode = ExpandHigherSort | ExpandAll` is the whole policy surface.
- `expand : mode -> sorts -> grammar -> grammar` is the only public entry point.
- The interface comment encodes the key invariant: `ExpandHigherSort` is guaranteed terminating, while `ExpandAll` is only safe after an external termination check.

## Control Flow
From the interface alone, callers first obtain `sorts` from `SortInference`, then invoke `expand` with a chosen mode. The module does not expose intermediate graph nodes, queues, or naming machinery, so specialization strategy is intentionally opaque.

## Dependencies
It opens `Syntax` and `SortInference`, so callers work with the standard Menhir grammar AST and the inferred sort environment.

## Integration Points
The interface positions this module between sort inference and later grammar normalization/back-end stages. The comments explicitly reference `CheckSafeParameterizedGrammar` as the prerequisite for whole-grammar expansion.

## Risks
The main operational risk is misuse of `ExpandAll`: the signature cannot enforce the safety precondition, so callers must respect the documented sequencing themselves.

## Test/Build Signals
The strongest signal is the contract in the comments. Integration tests should cover both modes, verify that `ExpandHigherSort` terminates on recursive higher-order parameterization, and ensure callers only use `ExpandAll` in pipelines that include the safety check.
