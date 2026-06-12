# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-97.c

## Purpose
Focuses on `_BitInt(1)` arithmetic with `-fwrapv`, especially pre/post increment, decrement, division, subtraction, and unary negation on the smallest signed bit-precise type.

## Important APIs/Data Structures
`bar` takes three `_BitInt(1)` arrays and emits eight results into `a` while mutating elements of `b` through `++`, `--`, and post-inc/dec forms. `main` defines input arrays `f` and `g`, the expected output array `h`, and checks both computed results and selected post-mutation states.

## Control Flow
`main` populates the test arrays, calls `bar`, then iterates over all eight positions. For indexes above two, it additionally checks that the mutated `f[i]` matches `g[i]`, which verifies the side effects of the pre/post update operators as well as their result values.

## Dependencies
The file depends on `_BitInt`, GCC `noipa`, `__builtin_abort`, and the `-fwrapv` option. It is compiled as C2Y code with pedantic diagnostics.

## Integration Points
This is a narrow language/runtime regression for one-bit signed arithmetic in the C2Y `_BitInt` model. It sits at the boundary between front-end semantics and low-level codegen for update expressions.

## Risks
One-bit signed arithmetic is easy to mis-handle because wrapping, negation, and division all collapse onto the tiny domain `{0, -1}`. Since the harness is `dg-do compile`, the runtime oracle is informative but not automatically enforced by the standard testsuite path.

## Test/Build Signals
The harness only requires successful compilation. The embedded `main` provides an executable oracle for manual runs or alternate harness modes, but the default test signal is whether GCC accepts and lowers the code without errors.
