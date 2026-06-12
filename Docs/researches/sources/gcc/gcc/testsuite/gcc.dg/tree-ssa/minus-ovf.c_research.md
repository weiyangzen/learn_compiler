# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/minus-ovf.c

## Purpose
This test exercises GCC tree-SSA overflow-aware simplification behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-not: remove in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(unsigned a, unsigned b), g(unsigned a, unsigned b), h(unsigned a, unsigned b), i(unsigned a, unsigned b).

## Control Flow
The file defines 4 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O -fdump-tree-optimized.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-not: remove in optimized.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O -fdump-tree-optimized. Verification signals: tree-dump-not: remove in optimized.
