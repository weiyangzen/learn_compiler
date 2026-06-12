# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/asimd-mul-to-shl-sub.c

## Purpose
This file checks a specific AArch64 AdvSIMD optimization: multiplying a vector by `65535` should become `shl` followed by `sub` instead of a generic multiply. It is a compact regression for constant-multiply pattern recognition.

## Important APIs/Data Structures
The only API surface is `<arm_neon.h>` with `uint32x4_t foo(uint32x4_t a)`. The expected instruction sequence is encoded in the comment regex ahead of the function. Headers/templates referenced: `<arm_neon.h>`. Locally visible functions: `shl`.

## Control Flow
`foo` returns `a * 65535`. `check-function-bodies` then matches the saved assembly and requires `shl` plus `sub` with the same temporary register.

## Dependencies
Dependencies are the vector target requirement, `-Ofast`, and the function-body matcher.

## Integration Points
It integrates with the backend combine that recognizes `x * (2^n - 1)` as `(x << n) - x` for vector lanes.

## Risks
A different but equivalent lowering would fail the regex even if performance stays acceptable.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-require-effective-target vect_int } */`; `/* { dg-options "-Ofast" } */`. Assembler/dump checks: `/* { dg-final { check-function-bodies "**" "" "" } } */`.
