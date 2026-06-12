# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1_mf8_x4.c

## Purpose
This file validates four-register tuple loads for `mfloat8` data under SVE2.1 ACLE. It checks that `svld1_mf8_x4` and `svld1_vnum_mf8_x4`, plus generic `x4` aliases, lower to `ld1b` four-register loads for `svmfloat8x4_t`.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` generates the scenario functions and ties them to expected regex matches.
- The main interfaces are `svmfloat8x4_t`, `mfloat8_t`, `svld1_mf8_x4`, `svld1_x4`, `svld1_vnum_mf8_x4`, and `svld1_vnum_x4`.
- Tuple placement and predicate remapping are covered via starts at `z0`, `z17`, `z22`, `z28` and predicates `pn0`, `pn7`, `pn8`, `pn15`.

## Control Flow
- The file assembles when `aarch64_asm_sve2p1_ok` is available and otherwise compile-tests only.
- `+sve2p1` is always enabled, with optional `+sme2` under `STREAMING_COMPATIBLE`.
- Coverage includes base loads, unscaled register-index loads `[x0, x1]`, `svcntb()`-scaled offsets over the `x4` range (`+1,+2,+3,+4,+28,+32` and `-1,-2,-3,-4,-32,-36`), destination/predicate alias cases, and immediate or variable `vnum` forms.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC support for `mfloat8` tuple loads and DejaGNU assembly-body checking.

## Integration Points
- Validates lowering from both typed and generic ACLE entry points to `ld1b {zN.b - zN+3.b}, pnM/z, [...]`.
- Checks address canonicalization across `incb`, `decb`, direct `mul vl`, fallback materialized addresses, and `madd`/`mul` for dynamic `vnum`.

## Risks
- Equivalent address-generation sequences are allowed, which reduces sensitivity to exact backend instruction choice.
- Breakage can come from immature `mfloat8` support, tuple-width allocation errors, predicate remap bugs, or generic/typed alias mismatches.

## Test/Build Signals
- The final gate is `check-function-bodies "**" "" "-DCHECK_ASM"` with an ILP32 exclusion.
- Passing indicates that all checked functions emitted acceptable `ld1b` four-register tuple-load assembly.
