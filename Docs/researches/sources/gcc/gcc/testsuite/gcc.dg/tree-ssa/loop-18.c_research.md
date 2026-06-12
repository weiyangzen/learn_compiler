# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-18.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: MEM (1x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo(unsigned *p, unsigned n). Declared helpers or externals: bar(void).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as bar, foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized. External or forward-declared call surfaces include bar(void).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump-times: MEM (1x) in optimized; tree-dump-times: \[^\\n\\r\]*= \\*  (0x) in optimized. Embedded comments narrow the expected optimizer contract, for example: A test for # of iterations estimation. We know that I does not overflow, thus we can perform strength reduction (even though the 32-bit variable i is first extended to 64-bit type)..

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Check that the memory reference was replaced with MEM, and that there is no multiplication..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized. Verification signals: tree-dump-times: MEM (1x) in optimized; tree-dump-times: \[^\\n\\r\]*= \\*  (0x) in optimized.
