# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1_mf8_x2.c

## Purpose
This file validates SVE2.1 tuple loads for `mfloat8` data. It checks that `svld1_mf8_x2` and `svld1_vnum_mf8_x2`, along with generic `x2` aliases, lower to `ld1b` pair loads for `svmfloat8x2_t`.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is used to stamp out named functions with expected body regexps.
- The core interfaces are `svmfloat8x2_t`, `mfloat8_t`, `svld1_mf8_x2`, `svld1_x2`, `svld1_vnum_mf8_x2`, and `svld1_vnum_x2`.
- Predicate remapping and nonzero tuple starts are covered with `pn0/pn7/pn8/pn15` and `z0/z17/z22/z28`.

## Control Flow
- The file is assembled for `aarch64_asm_sve2p1_ok` targets and otherwise compile-checked.
- `+sve2p1` is always active, with optional `+sme2` when `STREAMING_COMPATIBLE` is defined.
- Coverage spans base loads, unscaled register-index loads `[x0, x1]`, `svcntb()`-scaled positive and negative displacements (`+1,+2,+14,+16` and `-1,-2,-16,-18`), tuple-start alias cases, predicate remaps, and `vnum` forms with immediate and variable indices.

## Dependencies
- Includes `test_sve_acle.h`.
- Relies on GCC support for `mfloat8` ACLE builtins and DejaGNU's assembly matching machinery.

## Integration Points
- Checks that both typed and generic intrinsics route to the same backend `ld1b` tuple-load patterns.
- Probes canonical address formation through `incb`, `decb`, `addvl`, `mul vl`, and `madd`/`mul` for computed `vnum` inputs.

## Risks
- Because the regexes accept multiple legal address-materialization paths, subtle backend quality regressions may remain undetected.
- Problems here could reflect immature `mfloat8` support, tuple register grouping bugs, or mismatches between typed and generic overload handling.

## Test/Build Signals
- The end-of-file check is `check-function-bodies` with `-DCHECK_ASM` and `{ ! ilp32 }`.
- A pass indicates the compiler produced the expected `ld1b` pair-load assembly for every named case.
