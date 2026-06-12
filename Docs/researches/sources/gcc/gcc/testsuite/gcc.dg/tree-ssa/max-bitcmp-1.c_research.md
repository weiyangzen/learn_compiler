# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/max-bitcmp-1.c

## Purpose
This test exercises GCC tree-SSA tree-SSA optimization coverage behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/95906. The expected proof point is the presence or absence of tree-dump-not:  -\[a-zA-Z_\] in forwprop1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f2(int a, int b).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-forwprop -fdump-tree-optimized.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from forwprop1, optimized. Primary harness assertions include tree-dump-not:  -\[a-zA-Z_\] in forwprop1; tree-dump-not:  &  in forwprop1. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/95906.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around In optimized we should have a max..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-forwprop -fdump-tree-optimized. Verification signals: tree-dump-not:  -\[a-zA-Z_\] in forwprop1; tree-dump-not:  &  in forwprop1; tree-dump-not:  . -1 in forwprop1; tree-dump-times: MAX_EXPR  (1x) in optimized.
