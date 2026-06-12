# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cntd.c

## Purpose
This file checks scalar vector-length queries based on `svcntd` for `doubleword` counts. It does not just verify raw counts; it also verifies that arithmetic on the returned count is recognized well enough for the backend to select `cntd/rdvl/incd/decd` patterns instead of falling back to generic scalar code.

## Important APIs/Data Structures
The main API is `svcntd()`, wrapped inside many `PROTO`-declared functions that return `uint64_t` or update a `uint64_t` input. The important data structure here is really the scalar count value itself and how it flows through multiply, negate, increment, and decrement expressions.

## Control Flow
The file is organized as a catalog of tiny one-expression functions. The early functions return direct or scaled counts, then later blocks test negative scaling and accumulator updates via add/sub expressions. The assembly comments explicitly capture transition points where code generation should switch between direct `cnt*`, `rdvl`, shifts, and `cntd/rdvl/incd/decd` forms; small multipliers plus increment and decrement cases such as 7, 9, 18, and 30.

## Dependencies
The file includes `test_sve_acle.h` and uses a file-level `check-function-bodies` directive. It depends on the surrounding GCC testsuite machinery to compile for AArch64 SVE, but it does not request extra per-file options.

## Integration Points
This source sits at the boundary between ACLE builtin expansion and middle-end/backend optimization. It validates that count expressions survive front-end lowering in a form that the AArch64 backend can still recognize as scalable-vector-length arithmetic.

## Risks
The biggest risk is phase-ordering drift: if the expression is canonicalized differently, GCC may still compute the right value but miss the specialized `cnt*`, `rdvl`, `inc*`, or `dec*` instruction. The comments also acknowledge a few places where multiple sequences could be acceptable, so over-constraining or under-constraining the regexes is another maintenance risk.

## Test/Build Signals
The build signal is purely assembly-based through `dg-final { check-function-bodies ... }`. There are no runtime checks, but the breadth of immediates in the file makes mismatches easy to localize to a specific lowering rule.

