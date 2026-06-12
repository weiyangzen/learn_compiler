# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1_s8_x2.c

## Purpose
This source validates signed byte `x2` tuple loads for SVE2.1 ACLE. It ensures that `svld1_s8_x2` and `svld1_vnum_s8_x2`, together with the generic aliases, lower to `ld1b` pair loads for `svint8x2_t`.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` generates the checked scenario functions.
- The file revolves around `svint8x2_t`, `int8_t`, `svld1_s8_x2`, `svld1_x2`, `svld1_vnum_s8_x2`, and `svld1_vnum_x2`.
- It also probes tuple starts at `z17`, `z22`, and `z28`, and predicate remapping among `pn0`, `pn7`, `pn8`, and `pn15`.

## Control Flow
- The test assembles on SVE2.1-capable assemblers and otherwise compiles only.
- It enables `+sve2p1` for the file and conditionally adds `+sme2` when `STREAMING_COMPATIBLE` is defined.
- The scenario set covers base loads, unscaled register-index loads `[x0, x1]`, `svcntb()`-scaled offsets (`+1,+2,+14,+16` and `-1,-2,-16,-18`), destination and predicate aliasing cases, and `vnum` forms with immediate and variable `x1` indices.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's byte-sized SVE tuple-load support and DejaGNU's assembly-body matcher.

## Integration Points
- Confirms consistent lowering from typed and generic ACLE APIs to backend `ld1b` pair loads.
- Exercises range handling and address formation via `incb`, `decb`, `addvl`, direct `mul vl`, and `madd`/`mul` in the variable-`vnum` path.

## Risks
- The regexes allow equivalent addressing sequences, so this test does not lock the backend to a single exact instruction recipe.
- Failures can indicate byte-scaling mistakes, tuple pairing issues, predicate remap bugs, or mismatched generic/typed overload handling.

## Test/Build Signals
- Final validation uses `check-function-bodies` with `-DCHECK_ASM` and excludes ILP32.
- A passing result means all named functions produced acceptable `ld1b` pair-load assembly.
