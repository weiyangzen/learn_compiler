# Research: sources/gcc/gcc/testsuite/gcc.dg/cold-1.c

## Purpose
Verifies `-Wsuggest-attribute=cold` suggests `cold` only for truly aborting control flow and not for a function with an alternative non-returning external path.

## Important APIs/Data Structures
Defined functions: `foo1`. External contracts used by the test: `void abort (void), void do_something_interesting_and_never_return ()`.

## Control Flow
`foo1` has two branches that both end in `abort`, making it a cold-candidate diagnostic trigger. `foo2` mixes an external non-returning call with `abort`, ensuring the warning heuristic does not over-fire.

## Dependencies
Primary DejaGnu controls: `dg-do compile { target nonpic, dg-options "-O2 -Wsuggest-attribute=cold", dg-warning "cold" "detect cold candidate" { target *-*-*`. Runs only for `nonpic` targets, avoiding code-generation modes that could perturb the cold-function suggestion heuristic.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
Heuristic warnings are easy to destabilize. Over-reporting creates noisy suggestions, while under-reporting misses optimization hints the feature was designed to surface.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-O2 -Wsuggest-attribute=cold"`.
