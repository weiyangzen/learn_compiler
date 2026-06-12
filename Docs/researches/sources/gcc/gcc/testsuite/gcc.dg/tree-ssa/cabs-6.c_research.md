# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cabs-6.c

## Purpose
Builds orthogonal real and imaginary components and expects complex lowering to simplify their magnitude to an absolute value. The file header frames it as: Check that cabs is expanded during complex lowering and there is no sqrt (since it is a constant).

## Important APIs/data structures
Local entry points are f, __builtin_complex, __builtin_cabs. the key builtins under test are __builtin_complex, __builtin_cabs, __builtin_sqrt.

## Control flow
Each file is tiny and uses one or two helpers to construct a complex value before returning `__builtin_cabs`. The important control-flow event is not branching but how complex lowering rewrites the expression tree in `cplxlower1`. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 1 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -Ofast -fdump-tree-cplxlower1

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-not "__builtin_cabs " "cplxlower1", scan-tree-dump-not "__builtin_sqrt " "cplxlower1", scan-tree-dump-times "ABS_EXPR <" 1 "cplxlower1"

## Risks
The lowering risk is semantic drift when complex magnitude is rewritten: GCC must only replace `cabs` with `sqrt` or `ABS_EXPR` when the transformed tree is still equivalent for the tested shape and optimization mode.

## Test/build signals
Modes: compile. Options: -Ofast -fdump-tree-cplxlower1. Dump checks: scan-tree-dump-not "__builtin_cabs " "cplxlower1", scan-tree-dump-not "__builtin_sqrt " "cplxlower1", scan-tree-dump-times "ABS_EXPR <" 1 "cplxlower1".
