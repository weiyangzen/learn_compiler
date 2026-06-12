# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phiprop-9.c

## Purpose
This test exercises GCC tree-SSA PHI propagation behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/123120. The expected proof point is the presence or absence of tree-dump-times: Inserting PHI for result of load (1x) in phiprop1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: g(int i, int *d). Declared helpers or externals: f(int *).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 1 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-phiprop1-details -fdump-tree-release_ssa. External or forward-declared call surfaces include f(int *).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiprop1, release_ssa. Primary harness assertions include tree-dump-times: Inserting PHI for result of load (1x) in phiprop1; tree-dump-times: MIN_EXPR (1x) in release_ssa. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/123120.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around We should have MIN_EXPR early on..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-phiprop1-details -fdump-tree-release_ssa. Verification signals: tree-dump-times: Inserting PHI for result of load (1x) in phiprop1; tree-dump-times: MIN_EXPR (1x) in release_ssa.
