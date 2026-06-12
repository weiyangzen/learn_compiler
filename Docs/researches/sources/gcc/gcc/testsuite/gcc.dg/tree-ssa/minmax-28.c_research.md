# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/minmax-28.c

## Purpose
This test exercises GCC tree-SSA min/max tree folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-not: MAX_EXPR in dom2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: max1(int a, int b), max2(int a, int b), max3(int a, int b), max4(int a, int b), max5(int a, int b), max6(int a, int b), max7(int a, int b), max8(int a, int b).

## Control Flow
The file defines 16 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 16 explicit conditional(s), 32 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-dom2 -fno-tree-vrp.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from dom2. Primary harness assertions include tree-dump-not: MAX_EXPR in dom2.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-dom2 -fno-tree-vrp. Verification signals: tree-dump-not: MAX_EXPR in dom2.
