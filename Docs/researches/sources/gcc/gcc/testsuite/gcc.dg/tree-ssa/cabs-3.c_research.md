# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cabs-3.c

## Purpose
Uses purely real and purely imaginary constructions so complex lowering can collapse `cabs` to plain absolute-value expressions. The file header frames it as: Check that cabs is expanded during complex lowering.

## Important APIs/data structures
Local entry points are f, __builtin_cabs, f1, __builtin_complex. the key builtins under test are __builtin_cabs, __builtin_complex, __builtin_sqrt.

## Control flow
Each file is tiny and uses one or two helpers to construct a complex value before returning `__builtin_cabs`. The important control-flow event is not branching but how complex lowering rewrites the expression tree in `cplxlower1`. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 2 `return`.

## Dependencies
`dg-do` modes: compile { target sqrt_insn compiler options: -Ofast -fdump-tree-cplxlower1

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-not "__builtin_cabs " "cplxlower1", scan-tree-dump-not "__builtin_sqrt " "cplxlower1", scan-tree-dump-times "ABS_EXPR <" 2 "cplxlower1"

## Risks
The lowering risk is semantic drift when complex magnitude is rewritten: GCC must only replace `cabs` with `sqrt` or `ABS_EXPR` when the transformed tree is still equivalent for the tested shape and optimization mode.

## Test/build signals
Modes: compile { target sqrt_insn. Options: -Ofast -fdump-tree-cplxlower1. Dump checks: scan-tree-dump-not "__builtin_cabs " "cplxlower1", scan-tree-dump-not "__builtin_sqrt " "cplxlower1", scan-tree-dump-times "ABS_EXPR <" 2 "cplxlower1".
