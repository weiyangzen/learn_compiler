# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/popcount2.c

## Purpose
This test exercises GCC tree-SSA popcount recognition behavior in a small run-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump-times: __builtin_popcount|\\.POPCOUNT (1x) in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: foo(long b), main().

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 3 explicit conditional(s), 2 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as __builtin_abort, foo, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fno-tree-ch -fdump-tree-optimized. Target gating comes from popcountl.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Because the harness executes the binary, semantic correctness is checked in addition to textual optimization evidence. Primary harness assertions include tree-dump-times: __builtin_popcount|\\.POPCOUNT (1x) in optimized.

## Risks
Runtime-checking variants can fail either because of a misoptimization or because the optimizer no longer reaches the intended canonical form.

## Test/Build Signals
Build mode: run. Compiler configuration: -O2 -fno-tree-ch -fdump-tree-optimized. Verification signals: tree-dump-times: __builtin_popcount|\\.POPCOUNT (1x) in optimized.
