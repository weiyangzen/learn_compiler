# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/minmax-24.c

## Purpose
This test exercises GCC tree-SSA min/max tree folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/96694. The expected proof point is the presence or absence of tree-dump: ~y_\[0-9\]+.D.; in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: min(int a, int b), max(int a, int b), max_not(int x, int y), min_not(int c, int d).

## Control Flow
The file defines 4 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump: ~y_\[0-9\]+.D.; in optimized; tree-dump-not: ~x_\[0-9\]+.D.; in optimized. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/96694.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around PR tree-optimization/96694.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized. Verification signals: tree-dump: ~y_\[0-9\]+.D.; in optimized; tree-dump-not: ~x_\[0-9\]+.D.; in optimized; tree-dump: MIN_EXPR <x_\[0-9\]+.D., _\[0-9\]+>|MIN_EXPR <_\[0-9\]+, x_\[0-9\]+.D.> in optimized; tree-dump: ~d_\[0-9\]+.D.; in optimized.
