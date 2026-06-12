# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/modref-2.c

## Purpose
This test exercises GCC tree-SSA mod/ref alias analysis behavior in a small run-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise.

## Important APIs/Data Structures
Defined functions: recursive(int *a, int *b, int *c, int level), main(). Global state under optimization pressure: aa.

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 3 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as __builtin_abort, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. Because the harness executes the binary, semantic correctness is checked in addition to textual optimization evidence.

## Risks
Runtime-checking variants can fail either because of a misoptimization or because the optimizer no longer reaches the intended canonical form.

## Test/Build Signals
Build mode: run. Compiler configuration: -O2. Verification relies on successful compile or run completion under the declared optimization flags.
