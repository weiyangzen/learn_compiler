# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/mulexactdiv-6.c

## Purpose
This test exercises GCC tree-SSA multiply and exact-division folding behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise.

## Important APIs/Data Structures
Defined functions: TEST_CMP(f1, 2, ~0U >> 1, 6) TEST_CMP (f2, 2, ~(~0U >> 2), 10) void cmp1 (int x), cmp2(int x). Macros shaping the scenario: TEST_CMP.

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 5 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as __builtin_abort, __builtin_unreachable, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fwrapv -fdump-tree-optimized-raw. Preprocessor control points include TEST_CMP.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers.

## Risks
Runtime-checking variants can fail either because of a misoptimization or because the optimizer no longer reaches the intended canonical form.

## Test/Build Signals
Compiler configuration: -O2 -fwrapv -fdump-tree-optimized-raw. Final directives: /* { dg-final { scan-tree-dump-not {<[a-z]*_div_expr,} "optimized" } } */; /* { dg-final { scan-tree-dump-not {<rshift_expr,} "optimized" } } */; /* { dg-final { scan-tree-dump-not {gimple_call <} "optimized" } } */.
