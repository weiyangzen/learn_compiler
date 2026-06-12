# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/clz-complement-char.c

## Purpose
Recognizes the bit-width count obtained by shifting a byte until zero as a CLZ-complement pattern.

## Important APIs/data structures
Local entry points are PREC, foo, main. the key builtins under test are __builtin_abort, __builtin_clz. helper macros include PREC.

## Control flow
The source keeps the loops explicit and, for run tests, validates runtime behavior with `__builtin_abort`. The optimized dump is then expected to show a single CLZ-style builtin or instruction pattern instead of the hand-written loop. Observed control-flow markers in the source: 3 `if`, 0 `for`, 1 `while`, and 2 `return`. Because the test is runnable, the source also uses `__builtin_abort`-guarded assertions to verify runtime equivalence in addition to dump checks.

## Dependencies
`dg-do` modes: run effective-target requirements: clz compiler options: -O2 -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-times "__builtin_clz|\\.CLZ" 1 "optimized"

## Risks
These tests protect both recognition and semantics: the loop must be replaced by a CLZ-family operation when valid, but the zero case and bit width must still match the hand-written implementation. Target gating matters here: architecture width, floating layout, or builtin availability can change the exact dump form or the warning bounds that the test assumes.

## Test/build signals
Modes: run. Options: -O2 -fdump-tree-optimized. Targets: clz. Dump checks: scan-tree-dump-times "__builtin_clz|\\.CLZ" 1 "optimized".
