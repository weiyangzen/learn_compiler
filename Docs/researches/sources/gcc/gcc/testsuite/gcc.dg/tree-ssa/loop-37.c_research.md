# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-37.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small link-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-not: my_array in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: f0(void), f1(int a []), main(). Declared helpers or externals: link_error(void). Global state under optimization pressure: my_array [3].

## Control Flow
The file defines 3 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 2 loop construct(s), 1 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized. External or forward-declared call surfaces include link_error(void).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-not: my_array in optimized.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: link. Compiler configuration: -O2 -fdump-tree-optimized. Verification signals: tree-dump-not: my_array in optimized.
