# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi_on_compare-1.c

## Purpose
This test exercises GCC tree-SSA PHI-on-compare threading behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: Removing basic block (1x) in dom2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(long a, long b, long c, long d, long x). Declared helpers or externals: g(int), g1(int).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 2 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, g1, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -Ofast -fdump-tree-dom2 -fdump-tree-optimized-details-blocks. External or forward-declared call surfaces include g(int), g1(int).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from dom2, optimized. Primary harness assertions include tree-dump-times: Removing basic block (1x) in dom2; tree-dump-not: Invalid sum in optimized. Embedded comments narrow the expected optimizer contract, for example: This is actually a regression. The backward threader cannot thread the above scenario, but it is being caught by the DOM threader which still uses the forward threader. We should implement this optimization in the backward threader before killing the forward threader. Similarly for the other phi_on_compare- .c tests..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around This is actually a regression. The backward threader cannot thread the above scenario, but it is being caught by the DOM threader which still uses the forward threader. We should implement this optimization in the backward threader before killing the forward threader. Similarly for the other phi_on_compare- .c tests..

## Test/Build Signals
Build mode: compile. Compiler configuration: -Ofast -fdump-tree-dom2 -fdump-tree-optimized-details-blocks. Verification signals: tree-dump-times: Removing basic block (1x) in dom2; tree-dump-not: Invalid sum in optimized.
