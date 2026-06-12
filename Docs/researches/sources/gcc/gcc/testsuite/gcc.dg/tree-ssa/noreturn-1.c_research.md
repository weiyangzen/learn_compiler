# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/noreturn-1.c

## Purpose
This test exercises GCC tree-SSA noreturn control-flow cleanup behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: __builtin_unreachable (4x) in ssa in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo1(int *p, int y), foo2(int *p, int y), foo3(int *p, int y), foo4(int *p, int y). Declared helpers or externals: bar1(void), bar2(void), bar3(void), bar4(void).

## Control Flow
The file defines 4 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 2 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-ssa -std=gnu11. External or forward-declared call surfaces include bar1(void), bar2(void), bar3(void), bar4(void).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from ssa. Primary harness assertions include tree-dump-times: __builtin_unreachable (4x) in ssa.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-ssa -std=gnu11. Verification signals: tree-dump-times: __builtin_unreachable (4x) in ssa.
