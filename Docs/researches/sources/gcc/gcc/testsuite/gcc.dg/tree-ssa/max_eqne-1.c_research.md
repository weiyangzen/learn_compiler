# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/max_eqne-1.c

## Purpose
This test exercises GCC tree-SSA max-expression simplification behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/115275. The expected proof point is the presence or absence of tree-dump-not: max_expr,  in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: maxne(unsigned a, unsigned b), maxeq(unsigned a, unsigned b).

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 2 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-optimized-raw.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-not: max_expr,  in optimized; tree-dump-times: bit_ior_expr,  (2x) in optimized. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/115275.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around `max(a,b) == 0` should be optimized to `(a|b) == 0` for unsigned types..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-optimized-raw. Verification signals: tree-dump-not: max_expr,  in optimized; tree-dump-times: bit_ior_expr,  (2x) in optimized; tree-dump-times: eq_expr,  (1x) in optimized; tree-dump-times: ne_expr,  (1x) in optimized.
