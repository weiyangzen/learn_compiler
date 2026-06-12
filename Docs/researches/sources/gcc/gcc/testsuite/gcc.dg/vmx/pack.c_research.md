# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/pack.c

## Purpose
This runtime VMX test validates packing intrinsics that narrow or repack vector elements, including saturating and pixel-pack forms. It checks both ordinary narrowing and saturation edge cases.

## Important APIs/data structures
- `harness.h` provides the local `check(...)` assertion helper used throughout the VMX harness tests.
- Input vectors cover `vector unsigned/signed short`, `vector unsigned/signed int`, `vector bool short/int`, and `vector pixel`.
- Result APIs under test are `vec_pack`, `vec_packpx`, `vec_packs`, and `vec_packsu`.
- Expected vectors encode both ordinary narrowing results and saturation clamps such as `255`, `65535`, `127`, and `-128`.

## Control flow
- `test()` initializes source vectors and expected vectors.
- It executes each pack builtin once and stores results into local vectors.
- `check(vec_all_eq(...))` compares every produced vector against its expected constant.
- The harness passes only if all equality checks succeed.

## Dependencies
- Depends on VMX overloads from the test harness environment.
- Uses `vec_all_eq` for vector comparison and the harness `check` routine for reporting.
- No external state beyond local constants.

## Integration points
- Covers narrowing semantics used by GCC's VMX builtin lowering for byte, halfword, word, boolean, and pixel domains.
- The saturating cases exercise signed-vs-unsigned conversion policy, which is easy to regress in builtin mapping or constant folding.

## Risks
- Saturation expectations are architecture-specific and assume the standard VMX interpretation of signed and unsigned narrowing.
- If the harness comparison helpers or vector literal handling change, failures may reflect setup rather than the pack builtin itself.

## Test/build signals
- Runtime-style harness test with no explicit `dg-*` options in the file body.
- Strong signal is the set of `check(vec_all_eq(...))` comparisons after each builtin call.
