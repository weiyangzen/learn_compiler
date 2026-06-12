# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1_u8_x2.c

## Purpose
This file tests unsigned byte `x2` tuple loads in the SVE2.1 ACLE suite. It verifies that `svld1_u8_x2` and `svld1_vnum_u8_x2`, along with generic aliases, lower to `ld1b` pair loads for `svuint8x2_t`.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` generates the named functions and their assembly-body expectations.
- The primary types and intrinsics are `svuint8x2_t`, `uint8_t`, `svld1_u8_x2`, `svld1_x2`, `svld1_vnum_u8_x2`, and `svld1_vnum_x2`.
- The file also probes nontrivial tuple starts and predicate remaps through `z17/z22/z28` and `pn0/pn7/pn8/pn15`.

## Control Flow
- The DejaGNU directives select assemble-only testing for `aarch64_asm_sve2p1_ok` targets and compile-only fallback otherwise.
- `+sve2p1` is always enabled, with optional `+sme2` in `STREAMING_COMPATIBLE` mode.
- Coverage spans base loads, unscaled register-index loads `[x0, x1]`, `svcntb()`-scaled positive and negative offsets (`+1,+2,+14,+16` and `-1,-2,-16,-18`), aliasing-sensitive destination and predicate cases, and `vnum` tests with immediate and variable indices.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's byte-sized tuple-load lowering and DejaGNU's `check-function-bodies` helper.

## Integration Points
- Validates lowering from typed and generic unsigned-byte ACLE entry points to backend `ld1b` pair loads.
- Exercises immediate-range and address-materialization logic through `incb`, `decb`, `addvl`, direct `mul vl`, and `madd`/`mul`.

## Risks
- Equivalent addressing sequences are intentionally permitted, so exact code-shape regressions may not be detected.
- Failures can reflect byte-scaling mistakes, tuple pairing bugs, predicate renaming issues, or generic/typed alias mismatches.

## Test/Build Signals
- The final verdict comes from `check-function-bodies` with `-DCHECK_ASM` and a `{ ! ilp32 }` restriction.
- Passing means that all named functions matched expected `ld1b` pair-load assembly.
