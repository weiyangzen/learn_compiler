# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-29.c

## Purpose
This test exercises GCC tree-SSA PHI optimization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/89263. The expected proof point is the presence or absence of tree-dump-not: gimple_cond  in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f0(_Bool a, _Bool b), f1(_Bool a, _Bool b), t0(_Bool a, _Bool b), t1(_Bool a, _Bool b).

## Control Flow
The file defines 4 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized-raw.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-not: gimple_cond  in optimized; tree-dump-times: bit_and_expr, (2x) in optimized. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/89263.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around PR tree-optimization/89263.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized-raw. Verification signals: tree-dump-not: gimple_cond  in optimized; tree-dump-times: bit_and_expr, (2x) in optimized; tree-dump-times: bit_ior_expr, (2x) in optimized; tree-dump-times: bit_not_expr, (2x) in optimized.
