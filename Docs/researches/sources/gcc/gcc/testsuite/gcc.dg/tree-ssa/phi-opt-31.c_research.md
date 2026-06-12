# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-31.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/94898. The expected proof point is the presence or absence of tree-dump-not: gimple_cond  in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(int x, int y).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 1 explicit conditional(s), 2 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized-raw.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-not: gimple_cond  in optimized; tree-dump-times: gt_expr, (1x) in optimized. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/94898.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around PR tree-optimization/94898.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized-raw. Verification signals: tree-dump-not: gimple_cond  in optimized; tree-dump-times: gt_expr, (1x) in optimized; tree-dump-not: ne_expr, in optimized.
