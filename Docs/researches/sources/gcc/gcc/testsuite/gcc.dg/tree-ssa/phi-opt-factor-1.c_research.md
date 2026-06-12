# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/phi-opt-factor-1.c

## Purpose
This test exercises GCC tree-SSA PHI factoring behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/116699 Make sure the return PREDICT has no factor in deciding if we factor out the conversion.. The expected proof point is the presence or absence of tree-dump-times: MAX_EXPR  (2x) in phiopt1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f0(int a, int b, int c), f1(int a, int b, int c).

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 2 explicit conditional(s), 3 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-phiopt.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from phiopt1. Primary harness assertions include tree-dump-times: MAX_EXPR  (2x) in phiopt1; tree-dump-times: MIN_EXPR  (2x) in phiopt1. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/116699 Make sure the return PREDICT has no factor in deciding if we factor out the conversion..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Both f1 and f0 should be optimized at phiopt1 to the same thing..

## Test/Build Signals
Compiler configuration: -O2 -fdump-tree-phiopt. Verification signals: tree-dump-times: MAX_EXPR  (2x) in phiopt1; tree-dump-times: MIN_EXPR  (2x) in phiopt1; tree-dump-not: if  in phiopt1.
