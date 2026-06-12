# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-vla-jump-1.c

## Purpose
This file regression-tests C99’s rule that `goto` must not jump into the scope of identifiers with variably modified type. It is a generated-style exhaustive matrix for VLA declarations and label placements, tied to bug 12913. The comments also position it as one member of a broader family split across VLA-only, VM-only, and switch-based variants.

## Important APIs/data structures
- DejaGnu directives:
  - `dg-do compile`
  - `dg-options "-std=iso9899:1999 -pedantic-errors"`
  - `dg-error "jump into scope of identifier with variably modified type"` on invalid cases.
  - Two trailing `dg-message` matchers for informative notes about where the label and declaration were defined.
- Generated function matrix:
  - `void fa0 (int n)` through `void fa288 (int n)` for 289 total scenarios.
  - Each function contains the same block skeleton with VLA declarations `b[n]` through `j[n]`, while varying label location, `goto` origin, and whether the jump crosses a VLA scope boundary.
- Implicit test matrix:
  - 177 functions carry `dg-error`, meaning they intentionally jump into forbidden scope.
  - The remaining functions are acceptance cases where the jump stays outside newly entered VLA scopes or loops to an already-active label.

## Control flow
Each function encodes one static-control-flow scenario:
1. A label `a:` is placed at one of several positions relative to nested blocks and VLA declarations.
2. A `goto a;` is placed at another position in the same skeleton.
3. GCC checks whether the transfer would enter the scope of any in-between VLA declaration.
4. If the jump crosses into a scope with variably modified objects not already active, the function is annotated with `dg-error`.
5. If no illegal scope entry occurs, compilation must succeed.

The repeated block pattern creates combinatorial coverage over outer block, inner block, after-declaration, and statement-tail positions. The last two `dg-message` directives intentionally absorb secondary notes from the compiler so richer diagnostics do not fail the test.

## Dependencies
- GCC semantic analysis for labels, gotos, block scope, and variably modified types.
- DejaGnu diagnostic matching for both primary errors and secondary notes.
- Strict C99 mode where VLA scope rules are enforced as standard constraints.

## Integration points
- Integrates with GCC’s jump-validity checks in the C front end, not just VLA parsing.
- Connects scope analysis, declaration lifetime modeling, and diagnostic emission.
- Acts as a companion to other `c99-vla-jump-*` tests, each slicing the same language rule through a different scenario family.

## Risks
- The file is mechanically repetitive, which suggests generation; manual edits can easily break the exhaustiveness pattern or mislabel a case.
- Error matching focuses on the semantic class of failure, so internal compiler changes that alter note placement or exact text may require coordinated testsuite maintenance.
- Because scenarios are flattened into one-line functions, debugging a failing case can be difficult without reformatting or regenerating the source.
- The coverage is broad for label/goto placement but limited to a single label name and one canonical nested-block shape.

## Test/build signals
- Pass signal: all 289 functions compile with exactly the expected acceptance/error split, and extra informative notes are matched by the trailing `dg-message` patterns.
- Failure signal: a missing error means GCC allowed an illegal jump into VLA scope; an unexpected error means GCC rejected a legal jump.
- The counts visible in the source are useful sanity markers:
  - 289 `faN` scenarios total.
  - 177 explicit `dg-error` expectations.
