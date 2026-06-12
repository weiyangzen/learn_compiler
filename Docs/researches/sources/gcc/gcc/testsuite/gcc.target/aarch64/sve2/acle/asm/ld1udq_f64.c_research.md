# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1udq_f64.c

## Purpose
This file tests the SVE2.1 `ld1udq` load for double-precision data. It verifies that `svld1udq_f64` and `svld1udq_vnum_f64`, together with their generic aliases, lower to `ld1d {zN.q}, p0/z, [...]` for `svfloat64_t`.

## Important APIs/Data Structures
- `TEST_LOAD` is the harness macro used to create and check each function.
- The key interfaces are `svfloat64_t`, `float64_t`, `svld1udq_f64`, `svld1udq`, `svld1udq_vnum_f64`, and `svld1udq_vnum`.
- Addressing relies on scalar base pointers and `svcntd()`-scaled vector-number offsets rather than tuple predicates or tuple register groups.

## Control Flow
- The file assembles only for `aarch64_asm_sve2p1_ok` and otherwise compile-checks only.
- It enables `+sve2p1` and explicitly skips `STREAMING_COMPATIBLE`.
- Coverage includes base loads, register-index loads with `[x0, x1, lsl 3]`, `svcntd()`-scaled offsets that map to `mul vl` positions (`+1,+3,+4` becoming `#2,#6` or `incb ... mul #4`, and `-1,-4,-5` becoming `#-2,#-8` or `decb ... mul #5`), plus `vnum` forms for immediates and a variable `x1`.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's SVE2.1 `ld1udq` builtin lowering and DejaGNU `check-function-bodies`.

## Integration Points
- Validates lowering from typed and generic `ld1udq` ACLE entry points to backend `ld1d {zN.q}, p0/z, [...]`.
- Exercises address selection for direct `mul vl`, `incb`/`decb`, and `madd` based variable-`vnum` computation, with the file encoding the expectation that one vector-number step corresponds to two `mul vl` units for `f64`.

## Risks
- The test allows alternate constant-materialization strategies for some offsets, so exact code shape is not completely fixed.
- Regressions can stem from `ld1udq`-specific lowering, element-size scaling, `vnum` interpretation, or backend address canonicalization.

## Test/Build Signals
- Final validation is `check-function-bodies "**" "" "-DCHECK_ASM"`.
- Passing means every named function matched an acceptable `ld1d {zN.q}` load shape.
