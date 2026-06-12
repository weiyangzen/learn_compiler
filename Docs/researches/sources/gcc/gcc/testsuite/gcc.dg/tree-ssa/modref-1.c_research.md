# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/modref-1.c

## Purpose
This test exercises GCC tree-SSA mod/ref alias analysis behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: return 123 in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: test(int *p), test1(), test2(), test3(), test4().

## Control Flow
The file defines 5 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-optimized.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump: return 123 in optimized; tree-dump: return 124 in optimized.

## Risks
Volatile accesses or noinline attributes are used to pin side effects and can make the test sensitive to inter-pass scheduling changes.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-optimized. Verification signals: tree-dump: return 123 in optimized; tree-dump: return 124 in optimized; tree-dump: return 125 in optimized; tree-dump: return 126 in optimized.
