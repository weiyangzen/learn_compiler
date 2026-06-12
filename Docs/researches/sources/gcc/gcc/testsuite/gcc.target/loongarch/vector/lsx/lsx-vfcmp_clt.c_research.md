# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_clt.c

## Purpose
This file verifies LSX compare-less-than behavior for floating-point vectors. It combines strict ordered less-than checks with unordered-inclusive less-than checks so the backend is validated for both predicate families and for both 32-bit and 64-bit floating lanes.

## Important APIs/data structures
- `__lsx_vfcmp_clt_s` and `__lsx_vfcmp_clt_d` cover ordered less-than.
- `__lsx_vfcmp_cult_s` and `__lsx_vfcmp_cult_d` cover unordered-or-less-than behavior.
- `__m128`, `__m128d`, and `__m128i` serve as float/double operands and integer result masks.
- `ASSERTEQ_64` is the single validation primitive used after each intrinsic call.

## Control flow
The program is a straight-line list of hand-authored cases. For each case it seeds operand lanes with exact bit patterns, computes no derived state locally, calls the chosen intrinsic, and compares the returned mask to a prepared expected mask. The progression moves across ordered `_s`, ordered `_d`, and unordered `_cult_*` checks, giving one source file combined coverage for related predicates.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- GCC testsuite execution under `-mlsx -w -fno-strict-aliasing`

## Integration points
The test plugs into the LoongArch LSX GCC testsuite as a runtime correctness check. It exercises the contract between GCC's intrinsic frontend definitions and the target backend instruction selection for less-than compare predicates.

## Risks
- The source uses literal lane encodings instead of symbolic floating constants, which is precise but makes maintenance harder.
- It assumes the mask convention of all-bits-set for true lanes and zero for false lanes; any harness or ABI mismatch would surface as failures.
- Coverage is focused on selected pathological values and does not prove full IEEE behavior beyond those samples.

## Test/build signals
- A build failure suggests LSX intrinsics are unavailable or misdeclared for the target.
- A runtime assertion failure points to incorrect compare predicate emission, wrong lane selection, or mishandled unordered cases.
- The presence of both ordered and unordered intrinsics in one file gives a useful signal when only one predicate family regresses.
