# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-9.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: g .t_\[0-9\]*.D., in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(int t, int c). Declared helpers or externals: g(int,int), h(int).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 1 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O -fdump-tree-optimized. External or forward-declared call surfaces include g(int,int), h(int).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump: g .t_\[0-9\]*.D., in optimized; tree-dump-times: PHI (1x) in optimized. Embedded comments narrow the expected optimizer contract, for example: The value e should have been replaced with t and there should be only one PHI..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around The value e should have been replaced with t and there should be only one PHI..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O -fdump-tree-optimized. Verification signals: tree-dump: g .t_\[0-9\]*.D., in optimized; tree-dump-times: PHI (1x) in optimized.
