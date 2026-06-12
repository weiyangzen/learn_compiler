# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/popcount.c

## Purpose
This test exercises GCC tree-SSA popcount recognition behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: __builtin_popcount|\\.POPCOUNT (3x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: PopCount(long b), PopCount2(long b), PopCount3(long b1). Declared helpers or externals: foo(int).

## Control Flow
The file defines 3 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 4 loop construct(s), 0 explicit conditional(s), 2 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O3 -fdump-tree-optimized -fno-tree-ch. Target gating comes from popcountl. External or forward-declared call surfaces include foo(int).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times: __builtin_popcount|\\.POPCOUNT (3x) in optimized.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O3 -fdump-tree-optimized -fno-tree-ch. Verification signals: tree-dump-times: __builtin_popcount|\\.POPCOUNT (3x) in optimized.
