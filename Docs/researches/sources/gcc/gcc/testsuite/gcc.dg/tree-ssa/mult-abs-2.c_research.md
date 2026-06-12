# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/mult-abs-2.c

## Purpose
This test exercises GCC tree-SSA absolute-value multiply simplification behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: ABS (8x) in gimple in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(float x), f1(float x), g(float x), g1(float x), h(float x), h1(float x), i(float x), i1(float x).

## Control Flow
The file defines 8 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 8 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as g, g1, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -ffast-math -fdump-tree-gimple. Target gating comes from c99_runtime.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from gimple. Primary harness assertions include tree-dump-times: ABS (8x) in gimple.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -ffast-math -fdump-tree-gimple. Verification signals: tree-dump-times: ABS (8x) in gimple.
