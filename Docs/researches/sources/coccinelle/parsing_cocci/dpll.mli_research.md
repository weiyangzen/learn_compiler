# Research: sources/coccinelle/parsing_cocci/dpll.mli

## Purpose
This interface exposes a boolean satisfiability query over a lightweight CNF encoding without exposing the helper routines used internally by the solver.

## Important APIs/Data Structures
- `dpll : (string list * string list) list -> bool` accepts a formula as a list of clauses, each clause being `(positive_literals, negative_literals)`.

## Control Flow
- The interface intentionally hides the preprocessing phases such as unit propagation and pure-literal elimination.
- The return type communicates a pure decision procedure rather than a model-producing solver.

## Dependencies
- No visible dependencies beyond OCaml lists and strings.

## Integration Points
- Any future caller can use this module as a drop-in SAT predicate without depending on parser-specific AST types.

## Risks
- The encoding is non-obvious from the signature alone; callers need implementation knowledge or external documentation to build formulas correctly.
- No witness assignment is returned, which limits utility for debugging or richer analyses.

## Test/Build Signals
- Interface-level regressions are compile-time visible.
- Semantic validation requires explicit SAT/UNSAT examples because the signature is too small to encode invariants.
