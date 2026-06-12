# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_f32_x4.c

## Purpose
This source checks 4-register float32 non-temporal tuple loads for SVE2.1. It makes sure `svldnt1_f32_x4` and `svldnt1_x4` lower to one `ldnt1w` tuple load over a valid 4-register group.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` drives function generation and regex validation.
- The main tuple type is `svfloat32x4_t`, with `float32_t` elements.
- The tested intrinsics are `svldnt1_f32_x4`, `svldnt1_x4`, `svldnt1_vnum_f32_x4`, and `svldnt1_vnum_x4`.
- The file stresses tuple register grouping, `svcntw()` scaling, predicate remapping, and runtime `vnum` arithmetic.

## Control Flow
The file is organized as a linear suite of macro-instantiated functions after the target pragmas. It covers indexed addressing with `lsl #2`, positive constants through `32 * svcntw()`, negative constants through `-36 * svcntw()`, awkward tuple destination groups, low-to-high predicate moves, and dynamic `vnum_x1` addressing with both accepted multiplication shapes.

## Dependencies
It depends on `test_sve_acle.h` and the GCC SVE2.1 feature configuration established by the file directives. No runtime support is needed because the test is compile-time and assembly-pattern based.

## Integration Points
The main integration point is `check-function-bodies`, which checks that front-end ACLE calls produce backend tuple-load bodies using `ldnt1w`. Because the tuple width is four registers, this file also indirectly validates legal register grouping behavior in the backend.

## Risks
Changes in register allocation, tuple grouping, or large-offset legalization can break this test even if semantics remain correct. The generic regex fallback around the `32`, `m36`, and `z17`/`z22` cases shows where backend freedom is already expected to vary.

## Test/Build Signals
The file is gated by `aarch64_asm_sve2p1_ok` for assembly and uses compile-only fallback otherwise. Success is a non-ILP32 body-check pass for every named `ldnt1w` tuple-load case.
