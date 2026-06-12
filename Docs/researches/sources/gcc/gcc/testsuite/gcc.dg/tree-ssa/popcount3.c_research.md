# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/popcount3.c

## Purpose
This test exercises GCC tree-SSA popcount recognition behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: __builtin_popcount|\\.POPCOUNT (1x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: PopCount(long b).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-phiopt4 -fdump-tree-optimized. Target gating comes from popcountl.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized, phiopt4. Primary harness assertions include tree-dump-times: __builtin_popcount|\\.POPCOUNT (1x) in optimized; tree-dump-times: if (0x) in phiopt4.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-phiopt4 -fdump-tree-optimized. Verification signals: tree-dump-times: __builtin_popcount|\\.POPCOUNT (1x) in optimized; tree-dump-times: if (0x) in phiopt4.
