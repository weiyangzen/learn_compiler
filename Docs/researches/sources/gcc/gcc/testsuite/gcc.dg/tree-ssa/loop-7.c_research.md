# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-7.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/19828. The expected proof point is the presence or absence of tree-dump-times: Moving statement (2x) in lim2 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: xxx(void). Declared helpers or externals: __attribute__((__const__)), __attribute__((__pure__)), foo(void).

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 1 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O1 -fdump-tree-lim2-details. External or forward-declared call surfaces include __attribute__((__const__)), __attribute__((__pure__)), foo(void).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from lim2. Primary harness assertions include tree-dump-times: Moving statement (2x) in lim2. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/19828.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Calls to cst_fun1 and pure_fun1 may be moved out of the loop. Calls to cst_fun2 and pure_fun2 should not be, since calling with k = 0 may be invalid..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O1 -fdump-tree-lim2-details. Verification signals: tree-dump-times: Moving statement (2x) in lim2.
