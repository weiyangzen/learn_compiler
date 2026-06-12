# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-cond-split-1.c

## Purpose
This test exercises GCC tree-SSA loop condition splitting behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: loop split on semi-invariant condition at false branch (3x) in lsplit in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: inc(int i), test1(int n), test2(int n, int p), test3(int n, int p), test4(int n, int p). Declared helpers or externals: do_something(void). Global state under optimization pressure: step.

## Control Flow
The file defines 5 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 4 loop construct(s), 8 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O3 -fdump-tree-lsplit-details. External or forward-declared call surfaces include do_something(void).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from lsplit. Primary harness assertions include tree-dump-times: loop split on semi-invariant condition at false branch (3x) in lsplit.

## Risks
Volatile accesses or noinline attributes are used to pin side effects and can make the test sensitive to inter-pass scheduling changes.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O3 -fdump-tree-lsplit-details. Verification signals: tree-dump-times: loop split on semi-invariant condition at false branch (3x) in lsplit.
