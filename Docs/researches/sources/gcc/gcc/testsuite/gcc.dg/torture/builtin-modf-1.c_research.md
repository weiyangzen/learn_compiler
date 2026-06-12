# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-modf-1.c

## Purpose
Checks folding of `modf`, including exact integral/fractional decomposition, sign preservation for signed zero, and special cases for infinities and NaNs.

## Important APIs/Data Structures
`CKSGN_*` compares signs, `CKIPTR`/`CKRES` are used by the special-case macros, `TESTIT_MODF` validates normal decompositions, `TESTIT_MODF2` checks infinities with classification helpers, and `TESTIT_MODF3` checks NaNs. `foo()` is the main harness.

## Control Flow
`foo` enumerates a long list of positive and negative inputs whose integer and fractional parts are known exactly, then special cases for `+-Inf` and `+-NaN`. `main` just calls `foo`.

## Dependencies
The file depends on `__builtin_modf*`, NaN/infinity constructors, classification builtins, copy-sign helpers, and target-specific FP options. The harness requires infinity support.

## Integration Points
This regression covers a builtin with pointer outputs and sign-sensitive semantics. It is useful for testing both folding and preservation of the decomposition contract.

## Risks
`modf` is tricky because both outputs are semantically important and both can carry signed-zero information. The test relies on repeated calls within conditions, so missed common-subexpression or evaluation-order issues could complicate diagnosis.

## Test/Build Signals
`dg-do link` indicates a folded-condition oracle, but the source lays out a detailed semantic matrix that effectively serves as executable documentation. Target-specific math options reflect known portability constraints for exact FP folding.
