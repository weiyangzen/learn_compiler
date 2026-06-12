# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/SortUnification.mli

## Purpose
This interface exposes Menhir's sort language and the unification API used by sort inference.

## Important APIs/Data Structures
- `type 'a structure = Arrow of 'a list` and `type sort = TVar of int | TNode of sort structure` define the decoded syntax tree.
- Abstract `type variable` hides union-find internals.
- Constructors and accessors: `star`, `arrow`, `fresh`, `domain`.
- Failure modes: `exception Unify` and `exception Occurs`.
- Conversion functions: `decode`, `ground`, `unground`, and `print`.

## Control Flow
Clients allocate variables, unify them while building constraints, then decode to `sort` after solving. `ground` is the final normalization step when unresolved variables should collapse to `*`.

## Dependencies
The signature references `GroundSort.sort` and documents that it implements sort inference over the grammar-specific arrow-to-star language.

## Integration Points
`SortInference` is the intended client. The interface is also the main documentation for the guarantees around decoded sorts and exception-based failure.

## Risks
`domain` is documented as a cautious low-level escape hatch; misuse can produce misleading reasoning in clients if called before enough unification has happened.

## Test/Build Signals
The interface suggests straightforward contract tests around occurs-check failures, mismatched arrows, domain extraction after unification, and printing of decoded results.
