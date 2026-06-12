# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_u32_x4.c

## Purpose
This file validates unsigned 32-bit 4-register tuple loads using the non-temporal `ldnt1` family. It checks that `svldnt1_u32_x4` and `svldnt1_x4` lower to `ldnt1w` over a legal tuple group.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the shared harness macro.
- The primary types are `svuint32x4_t` and `uint32_t`.
- The tested APIs are `svldnt1_u32_x4`, `svldnt1_x4`, `svldnt1_vnum_u32_x4`, and `svldnt1_vnum_x4`.
- The file stresses 4-register groups, `svcntw()`-scaled offsets, predicate remapping, and variable tuple-number arithmetic.

## Control Flow
After the target configuration, the file emits a linear matrix of functions covering base loads, indexed loads, positive and negative VL multiples, tuple destination edge cases, predicate remaps, and constant plus runtime `vnum` forms.

## Dependencies
It depends on `test_sve_acle.h`, GCC SVE2.1 feature support, and DejaGnu body checking. There are no direct dependencies beyond the local test harness.

## Integration Points
This file verifies that unsigned 32-bit tuple intrinsics integrate correctly with backend `ldnt1w` tuple-load selection and 4-register destination allocation. Typed and overloaded forms are checked in the same source to keep the contract aligned.

## Risks
The x4 shape is sensitive to allocator decisions and to changes in large-offset legalization. Cases involving `z17`, `z22`, `m36`, or `vnum_x1` are the highest-risk points for fragile body regexes.

## Test/Build Signals
The directives request assembly when `aarch64_asm_sve2p1_ok` is available and compile-only fallback otherwise. Success is defined by a passing non-ILP32 `check-function-bodies` result for every `ldnt1w` tuple-load case.
