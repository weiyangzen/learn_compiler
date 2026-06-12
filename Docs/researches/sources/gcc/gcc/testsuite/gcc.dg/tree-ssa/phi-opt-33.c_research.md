# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-33.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/100798. The expected proof point is the presence or absence of tree-dump-times: bit_xor_expr,  (1x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f(int a, int t).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized-raw.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times: bit_xor_expr,  (1x) in optimized; tree-dump-times: negate_expr,  (1x) in optimized. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/100798.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around This should be convert into t^-(a=='s')..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized-raw. Verification signals: tree-dump-times: bit_xor_expr,  (1x) in optimized; tree-dump-times: negate_expr,  (1x) in optimized; tree-dump-not: bit_not_expr,  in optimized.
