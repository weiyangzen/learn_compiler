# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1_s8_x4.c

## Purpose
This file verifies signed byte `x4` tuple-load lowering under SVE2.1 ACLE. It ensures that `svld1_s8_x4` and `svld1_vnum_s8_x4`, along with generic aliases, lower to `ld1b` four-register loads for `svint8x4_t`.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` stamps out the scenario functions and their regex expectations.
- The key types and intrinsics are `svint8x4_t`, `int8_t`, `svld1_s8_x4`, `svld1_x4`, `svld1_vnum_s8_x4`, and `svld1_vnum_x4`.
- The file exercises tuple starts at `z0`, `z17`, `z22`, and `z28`, and predicate remaps among `pn0`, `pn7`, `pn8`, and `pn15`.

## Control Flow
- The file assembles only for targets with `aarch64_asm_sve2p1_ok`; otherwise it is compile-tested.
- `+sve2p1` is always enabled, with optional `+sme2` in `STREAMING_COMPATIBLE` builds.
- Checked cases cover base loads, unscaled register-index loads `[x0, x1]`, `svcntb()`-scaled offsets over the wider `x4` range (`+1,+2,+3,+4,+28,+32` and `-1,-2,-3,-4,-32,-36`), tuple/predicate alias cases, and immediate or variable `vnum` loads.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's byte tuple-load lowering and DejaGNU body checking.

## Integration Points
- Validates lowering from typed and generic `x4` ACLE calls to backend `ld1b {zN.b - zN+3.b}, pnM/z, [...]`.
- Exercises address canonicalization through `incb`, `decb`, direct `mul vl`, full-address fallback for large offsets, and `madd`/`mul` for dynamic `vnum`.

## Risks
- Equivalent legal materialization paths are accepted, so exact backend code-shape regressions may not be caught.
- A failure can indicate tuple-width allocation bugs, byte-scaling problems, predicate remap issues, or generic/typed overload mismatches.

## Test/Build Signals
- Final validation is `check-function-bodies` with `-DCHECK_ASM` and a `{ ! ilp32 }` guard.
- Passing means all named functions matched acceptable `ld1b` four-register tuple-load patterns.
