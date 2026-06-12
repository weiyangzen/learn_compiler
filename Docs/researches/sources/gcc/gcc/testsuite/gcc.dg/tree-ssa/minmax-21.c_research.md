# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/minmax-21.c

## Purpose
This test exercises GCC tree-SSA min/max tree folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/109424. The expected proof point is the presence or absence of tree-dump-not: max_expr,  in forwprop1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: maxbool(int ab, int bb), minbool(int ab, int bb).

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 2 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-forwprop1-raw -fdump-tree-optimized-raw.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from forwprop1, optimized. Primary harness assertions include tree-dump-not: max_expr,  in forwprop1; tree-dump-not: min_expr,  in forwprop1. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/109424.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around There should only be 3 total bit_and_expr, one &1 for each function and one & for minbool..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-forwprop1-raw -fdump-tree-optimized-raw. Verification signals: tree-dump-not: max_expr,  in forwprop1; tree-dump-not: min_expr,  in forwprop1; tree-dump-times: bit_and_expr,  (3x) in optimized; tree-dump-times: bit_ior_expr,  (1x) in optimized.
