# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1_bf16_x4.c

## Purpose
This file verifies four-register tuple loads for bfloat16 data under SVE2.1 ACLE. It checks that `svld1_bf16_x4` and `svld1_vnum_bf16_x4`, together with the generic `x4` aliases, lower to `ld1h` four-register loads for `svbfloat16x4_t`.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` generates one function per scenario and binds it to an expected assembly regexp.
- The principal interfaces are `svbfloat16x4_t`, `bfloat16_t`, `svld1_bf16_x4`, `svld1_x4`, `svld1_vnum_bf16_x4`, and `svld1_vnum_x4`.
- The file stresses tuple starts at `z0`, `z17`, `z22`, and `z28`, plus predicate remaps from `pn0`, `pn7`, and `pn15` into tuple predicates.

## Control Flow
- DejaGNU assembles the file on `aarch64_asm_sve2p1_ok` targets and otherwise compile-checks it.
- `+sve2p1` is always active; `+sme2` is also enabled when `STREAMING_COMPATIBLE` is defined.
- The scenario matrix covers base loads, register-index loads with `[x0, x1, lsl #1]`, `svcnth()`-scaled displacements with the wider `x4` range (`+1,+2,+3,+4,+28,+32` and `-1,-2,-3,-4,-32,-36`), aliasing-sensitive destination tuples, predicate renaming, and `vnum` forms including the variable-`x1` case.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's bfloat16 SVE tuple-load builtins and the DejaGNU `check-function-bodies` helper.

## Integration Points
- Validates backend emission of `ld1h {zN.h - zN+3.h}, pnM/z, [...]` from both typed and generic ACLE entry points.
- Checks address canonicalization choices such as direct `mul vl`, `incb`/`decb`, fallback full-address materialization for large `32/-36` cases, and `madd`/`mul` for variable `vnum`.

## Risks
- Large-offset cases intentionally accept noncanonical address materialization, so backend regressions in exact code shape may still pass.
- Failures can indicate issues in tuple width handling, bfloat16 lowering, predicate-number remapping, or generic-to-typed alias resolution.

## Test/Build Signals
- The terminal validation is `check-function-bodies "**" "" "-DCHECK_ASM"` under `{ target { ! ilp32 } }`.
- Passing means the compiler produced acceptable `ld1h` four-register tuple loads for every checked case.
