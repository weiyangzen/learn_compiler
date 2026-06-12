# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1_u8_x4.c

## Purpose
This file validates unsigned byte `x4` tuple loads under SVE2.1 ACLE. It ensures that `svld1_u8_x4` and `svld1_vnum_u8_x4`, together with generic aliases, lower to `ld1b` four-register loads for `svuint8x4_t`.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` generates the named test functions and assembly regexps.
- The main interfaces are `svuint8x4_t`, `uint8_t`, `svld1_u8_x4`, `svld1_x4`, `svld1_vnum_u8_x4`, and `svld1_vnum_x4`.
- The file also checks tuple starts at `z0`, `z17`, `z22`, and `z28`, plus predicate remapping through `pn0`, `pn7`, `pn8`, and `pn15`.

## Control Flow
- The DejaGNU directives choose assemble-only mode for `aarch64_asm_sve2p1_ok` targets and compile-only fallback otherwise.
- `+sve2p1` is always enabled, and `+sme2` is appended only in `STREAMING_COMPATIBLE` configurations.
- Coverage spans base loads, unscaled register-index loads `[x0, x1]`, `svcntb()`-scaled offsets (`+1,+2,+3,+4,+28,+32` and `-1,-2,-3,-4,-32,-36`), alias-sensitive tuple starts, predicate remaps, and immediate or variable `vnum` addressing.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's byte tuple-load lowering and the DejaGNU body-check helper.

## Integration Points
- Validates lowering from typed and generic `x4` ACLE calls to backend `ld1b {zN.b - zN+3.b}, pnM/z, [...]`.
- Exercises address-generation choices such as `incb`, `decb`, direct `mul vl`, fallback address materialization, and `madd`/`mul` in the variable-`vnum` path.

## Risks
- Equivalent legal address-generation patterns are allowed, so exact backend canonicalization changes may not fail the test.
- Breakage can indicate tuple-width allocation bugs, byte-scaling errors, predicate handling issues, or generic/typed alias mismatches.

## Test/Build Signals
- Final validation is `check-function-bodies` with `-DCHECK_ASM` and `{ target { ! ilp32 } }`.
- Passing means all named functions matched acceptable `ld1b` four-register tuple-load assembly.
