# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/clz-char.c

## Purpose
Recognizes a manual leading-zero loop on `unsigned char` and replaces it with a single CLZ-style builtin while preserving runtime behavior.

## Important APIs/data structures
Local entry points are PREC, foo, main. the key builtins under test are __builtin_abort, __builtin_clz. helper macros include PREC.

## Control flow
The source keeps the loops explicit and, for run tests, validates runtime behavior with `__builtin_abort`. The optimized dump is then expected to show a single CLZ-style builtin or instruction pattern instead of the hand-written loop. Observed control-flow markers in the source: 4 `if`, 0 `for`, 1 `while`, and 3 `return`. Because the test is runnable, the source also uses `__builtin_abort`-guarded assertions to verify runtime equivalence in addition to dump checks.

## Dependencies
`dg-do` modes: run effective-target requirements: clzl compiler options: -O2 -fno-tree-ch -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-times "__builtin_clz|\\.CLZ" 1 "optimized"

## Risks
These tests protect both recognition and semantics: the loop must be replaced by a CLZ-family operation when valid, but the zero case and bit width must still match the hand-written implementation. Target gating matters here: architecture width, floating layout, or builtin availability can change the exact dump form or the warning bounds that the test assumes.

## Test/build signals
Modes: run. Options: -O2 -fno-tree-ch -fdump-tree-optimized. Targets: clzl. Dump checks: scan-tree-dump-times "__builtin_clz|\\.CLZ" 1 "optimized".
