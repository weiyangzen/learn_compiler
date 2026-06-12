# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/popcount5ll.c

## Purpose
This test exercises GCC tree-SSA popcount recognition behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/94800. The expected proof point is the presence or absence of tree-dump-times: \.POPCOUNT (1x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: popcount64c(unsigned long long x). Global state under optimization pressure: m1, m2, m4, shift.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized. Target gating comes from popcountll.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times: \.POPCOUNT (1x) in optimized; tree-dump-times: \.POPCOUNT (2x) in optimized. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/94800.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around PR tree-optimization/94800.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized. Verification signals: tree-dump-times: \.POPCOUNT (1x) in optimized; tree-dump-times: \.POPCOUNT (2x) in optimized.
