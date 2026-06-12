# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-47.c

## Purpose
This runtime regression for PR `tree-optimization/113361` checks that `__builtin_mul_overflow_p` still reports overflow when one operand is a widened `__int128` constant and the result type is `_BitInt(129)`. It specifically protects mixed-width folding around `int128` plus `_BitInt`.

## Important APIs/Data Structures
The file is small and uses two helpers, `foo(_BitInt(65))` and `bar(_BitInt(63))`, both returning the result of `__builtin_mul_overflow_p`. The only important data item is the implicit `_BitInt(129)` destination type used as the overflow probe.

## Control Flow
`main` is gated by `__BITINT_MAXWIDTH__ >= 129`. When the target supports that width, it calls `foo` and `bar` with the same decimal input and aborts if either builtin reports no overflow.

## Dependencies
The test depends on GCC C23 `_BitInt`, `__int128`, and `__builtin_mul_overflow_p`. DejaGnu directives require `bitint && int128`, use `-std=gnu23`, and skip some optimization/LTO modes unless expensive tests are enabled.

## Integration Points
This is wired into the GCC torture suite, so its value is in catching middle-end overflow-folding regressions that would surface during ordinary optimization passes rather than in any standalone library API.

## Risks
The main risk area is incorrect constant folding when the compiler mixes `__int128` and `_BitInt` ranges. A false negative here would let the optimizer assume a multiplication fits when it should overflow.

## Test/Build Signals
Success signal: the file compiles and runs without hitting `__builtin_abort()`. Build signal: targets without `_BitInt(129)` support compile only the trivial `return 0` path.
