# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi_on_compare-4.c

## Purpose
This test exercises GCC tree-SSA PHI-on-compare threading behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: Jumps threaded: 2 in threadfull1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(long a, long b, long c, long d, int x). Declared helpers or externals: g(int), g1(int).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 3 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, g1, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -Ofast -fdump-tree-threadfull1-stats. External or forward-declared call surfaces include g(int), g1(int).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from threadfull1. Primary harness assertions include tree-dump: Jumps threaded: 2 in threadfull1.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -Ofast -fdump-tree-threadfull1-stats. Verification signals: tree-dump: Jumps threaded: 2 in threadfull1.
