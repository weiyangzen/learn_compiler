# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/reachability.mli

## Purpose
This interface publishes a single reachability analysis entry point for pruning unreachable nonterminals from an unparameterized grammar.

## Important APIs/Data Structures
- `val trim : UnparameterizedSyntax.grammar -> UnparameterizedSyntax.grammar`
- The interface exposes no auxiliary traversal or warning machinery.

## Control Flow
- Interface-only file. The documented behavior is that `trim` restricts a grammar to nonterminals reachable from the start set.

## Dependencies
- Depends on `UnparameterizedSyntax.grammar`.
- Intended to be used by grammar-processing passes, not by low-level utilities.

## Integration Points
- Consumers can insert this pass into a preprocessing pipeline without depending on implementation details.
- Since the same type is used for input and output, it composes naturally with later grammar analyses.

## Risks
- The interface does not specify warning behavior or handling of malformed terminal/nonterminal references, so callers need implementation knowledge for diagnostic expectations.

## Test/Build Signals
- Minimal signature indicates a stable analysis pass boundary.
- Any regression would show up as changed grammar contents or missing/unexpected warnings in higher-level tests.
